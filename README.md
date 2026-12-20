# AI4HEP-agent

 

An MCP server exposing scholarly kinship tools powered by INSPIRE (literature/citations), arXiv (PDF access), and GROBID (PDF→TEI, in-text citations). Run via stdio and use with Claude Desktop or MCP Inspector.

## Features
- Fetch literature/author/citation metadata from **INSPIRE**; respect API limits (15 req / 5s).  
- Resolve arXiv IDs and download **PDF**; obey arXiv API etiquette (cache; add delays when paging).  
- Parse PDFs with **GROBID** `/api/processFulltextDocument` (optionally `segmentSentences=1`) to extract sections and in-text citations.  
- Compute **Kin(A,B)** = α·BibliographicCoupling + β·CoCitation + η·(φ_{A→B}+φ_{B→A})/2.  
- MCP tools: `pair_relation`, `citation_contexts`, `ingest_pdf`, `parse_pdf_tei`, `resolve_work`, `build_citation_graph`.
 


## License

Original work in this repository is licensed under [MIT + NO CLAUDE (MITNC-1.0)](LICENSE). Third-party materials retain their own terms.
In particular, [JHEP.bst](hackathon/LatexNew/JHEP.bst) and [jheppub.sty](hackathon/LatexNew/jheppub.sty) remain under the LaTeX Project Public License as stated in their headers.
