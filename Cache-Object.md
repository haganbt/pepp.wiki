


### Single and Nested Tasks

Merge key is a number e.g."0" based on how many result sets are sent to the cache:

```json
{
  "CACHE_ID": {
    "MERGE_KEY": {
      "result1": {},
      "result2": {}
    }
  }
}
```

Example: 

```json
{
  "xyz": {
    "0": {
      "high-tech": {
        "interactions": 1,
        "unique_authors": 1
      },
      "finance": {
        "interactions": 1,
        "unique_authors": 1
      }
    },
    "1": {
      "male": {
        "interactions": 1,
        "unique_authors": 1
      },
      "female": {
        "interactions": 1,
        "unique_authors": 1
      }
    }
  }
}
```

### Merged Tasks

Merge key is a number + "merged" e.g."0_merged" based on how many result sets are sent to the cache:

```json
{
  "CACHE_ID": {
    "MERGE_KEY": {
      "result1": {},
      "result2": {}
    }
  }
}
```