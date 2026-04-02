# AI Research Agent

A lightweight research automation script that searches the web and saves results to a Knowledge Base (KB) system.

## Features

- Web search via DuckDuckGo (using ddgs library)
- Content fetching from search results
- Automatic save to KB system under 'research' category
- Markdown-formatted research reports

## Requirements

```bash
pip install ddgs requests
```

## Usage

```bash
# Set KB server URL (defaults to http://localhost:18080)
export KB_SERVER=http://your-kb-server:18080

# Run research
python research_agent.py "AI latest news"
```

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| KB_SERVER | http://localhost:18080 | KB server URL |

## Output

Saves a research report to KB with:
- Search query and timestamp
- Top 5 search results (title + URL)
- Summary extracted from first result

## KB API Format

The script saves to KB using this JSON format:

```json
{
  "title": "Research: <topic>",
  "content": "<markdown report>",
  "category": "research",
  "author": "research_agent",
  "target": "star"
}
```

## Use Cases

- Automated daily research summaries
- Topic deep-dives
- News monitoring
- Research workflow automation

## License

MIT - Free to use and modify.
