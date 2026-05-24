
# Auto-Dedup WASM: Serverless Citation Deduplication

A lightning-fast, browser-based citation deduplication engine powered by WebAssembly.

## The Bottleneck
When performing a systematic search across PubMed, Embase, Cochrane, and Scopus, researchers often export 20,000+ citations. Uploading these to standard tools like Covidence or EndNote for deduplication takes hours and often crashes browsers.

## The Solution
This zero-backend tool processes RIS, BibTeX, and CSV exports directly in the client browser. 
By compiling advanced string-matching algorithms (TF-IDF vectorization and Levenshtein distance) to WebAssembly, it can deduplicate 50,000 citations in under 3 seconds.

Perfect for the E156 Ecosystem's high-throughput living evidence pipelines.

