<p align="center">
  <a href="https://scrapfly.io/scrapers/idealista"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Idealista Scraper for Python. Properties and regional search." width="100%">
  </picture></a>
</p>

# Idealista Scraper for Python

Use `scrape_provinces` to explore regions. For a search you already configured, pass its URL to `scrape_search`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-idealista) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/idealista-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [idealista.py](idealista.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `crawl_search` | `url` | `max_scrape_pages` |
| `scrape_properties` | `urls` | None |
| `scrape_provinces` | `urls` | None |
| `scrape_search` | `url` | `max_scrape_pages` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_provinces '{"urls": ["URLS"]}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_provinces`

Search URLs for the selected provinces.

```json
{"type": "array", "items": {"type": "string"}}
```

<details>
<summary><code>crawl_search</code> · url, title, location, currency</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": "string"},
      "title": {"type": "string"},
      "location": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "price": {"type": ["integer", "null"]},
      "description": {"type": ["string", "null"]},
      "updated": {"type": ["string", "null"]},
      "features": {
        "type": ["object", "null"],
        "properties": {
          "Basic features": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "Amenities": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "Energy performance certificate": {"type": ["array", "null"], "items": {"type": ["string", "null"]}}
        }
      },
      "images": {"type": ["object", "null"]},
      "plans": {"type": ["array", "null"], "items": {"type": ["string", "null"]}}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_properties</code> · url, title, location, currency</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": "string"},
      "title": {"type": "string"},
      "location": {"type": ["string", "null"]},
      "currency": {"type": ["string", "null"]},
      "price": {"type": ["integer", "null"]},
      "description": {"type": ["string", "null"]},
      "updated": {"type": ["string", "null"]},
      "features": {
        "type": ["object", "null"],
        "properties": {
          "Basic features": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "Amenities": {"type": ["array", "null"], "items": {"type": ["string", "null"]}},
          "Energy performance certificate": {"type": ["array", "null"], "items": {"type": ["string", "null"]}}
        }
      },
      "images": {"type": ["object", "null"]},
      "plans": {"type": ["array", "null"], "items": {"type": ["string", "null"]}}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_search</code> · title, link, picture, price</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "title": {"type": ["string", "null"]},
      "link": {"type": "string"},
      "picture": {"type": ["string", "null"]},
      "price": {"type": ["integer", "null"]},
      "currency": {"type": ["string", "null"]},
      "parking_included": {"type": "boolean"},
      "details": {"type": "array", "items": {"type": "string"}},
      "description": {"type": "string"},
      "tags": {"type": "array", "items": {"type": "string"}},
      "listing_company": {"type": ["string", "null"]},
      "listing_company_url": {"type": ["string", "null"]}
    }
  }
}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/idealista-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
