# Intro
[dataset](https://www.kaggle.com/jrobischon/wikipedia-movie-plots/home)

```python
PUT _template/wiki_plots
{
  "index_patterns": ["wiki_plots"],
  "settings": {
    "number_of_shards": 1,
    "number_of_replicas": 0,
    "analysis": {
      "filter": {
        "english_stop": {
          "type": "stop",
          "stopwords": "_english_"
        },
        "english_stemmer": {
          "type": "stemmer",
          "language": "english"
        }
      },
      "analyzer": {
        "my_standard": {
          "tokenizer": "standard",
          "filter": [
            "lowercase",
            "english_stop",
            "english_stemmer"
          ]
        }
      }
    }
  },
  "mappings": {
    "movie": {
      "properties": {
        "cast": {
          "type": "text",
          "analyzer": "my_standard"
        },
        "director": {
          "type": "text",
          "analyzer": "my_standard",
          "fields": {
            "keyword": {
              "type": "keyword"
            }
          }
        },
        "genre": {
          "type": "keyword"
        },
        "origin": {
          "type": "text",
          "analyzer": "my_standard"
        },
        "page": {
          "type": "text",
          "analyzer": "my_standard"
        },
        "summary": {
          "type": "text",
          "analyzer": "my_standard"
        },
        "year": {
          "type": "long"
        }
      }
    }
  }
}
```

# Topics
## Search
## Aggregation
## Visualization
## Mappings
## Analyzers
## SQL

```
GET _xpack/sql?format=txt
{
  "query": "SELECT title, year FROM wiki_plots WHERE genre = 'mystery' AND year < 1941 ORDER BY year"
}
```


