<!-- trail:start -->
## Trail code

Code indexes live in .trail/cache/; session learnings live in .trail/learnings/.
Read relevant learnings before exploring. Use CodeGraph for precise source and
call paths when .codegraph/ exists. Trail commands:

- trail ask "<question>" --source: context with source locations.
- trail grep "<literal>": all indexed matches.
- trail skeleton <file>: signatures.
- trail callers <symbol>: call relationships.
- trail build: rebuild the local index; trail build --check: check freshness.

The project MCP server trail serves this directory's index.
<!-- trail:end -->
