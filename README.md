use anyhow::{Context, Result};
use clap::Parser;
use pulldown_cmark::{Options, Parser as MdParser, html};
use std::{fs, path::PathBuf};
use walkdir::WalkDir;

#[derive(Parser)]
struct Args {
    /// Source directory with .md files
    src: PathBuf,
    /// Output directory for generated HTML
    out: PathBuf,
    /// Add minimal HTML page wrapper
    #[arg(long)]
    page: bool,
}

fn convert_md_to_html(md: &str, page: bool) -> String {
    let mut opts = Options::empty();
    opts.insert(Options::ENABLE_TABLES);
    opts.insert(Options::ENABLE_TASKLISTS);
    let parser = MdParser::new_ext(md, opts);
    let mut html_out = String::new();
    html::push_html(&mut html_out, parser);

    if page {
        format!(r#"<!doctype html>
<html lang="en"><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><body>{}</body></html>"#, html_out)
    } else {
        html_out
    }
}

fn main() -> Result<()> {
    let args = Args::parse();
    fs::create_dir_all(&args.out).with_context(|| "creating out dir")?;

    for entry in WalkDir::new(&args.src).into_iter().filter_map(|e| e.ok()) {
        if entry.file_type().is_file() {
            let p = entry.path();
            if let Some(ext) = p.extension().and_then(|s| s.to_str()) {
                if ext.eq_ignore_ascii_case("md") || ext.eq_ignore_ascii_case("markdown") {
                    let rel = p.strip_prefix(&args.src).unwrap();
                    let mut out_path = args.out.join(rel);
                    out_path.set_extension("html");
                    if let Some(parent) = out_path.parent() { fs::create_dir_all(parent)?; }
                    let md = fs::read_to_string(p).with_context(|| format!("read {:?}", p))?;
                    let html = convert_md_to_html(&md, args.page);
                    fs::write(&out_path, html).with_context(|| format!("write {:?}", out_path))?;
                    println!("Generated {}", out_path.display());
                }
            }
        }
    }

    println!("Done. Output in {}", args.out.display());
    Ok(())
}
