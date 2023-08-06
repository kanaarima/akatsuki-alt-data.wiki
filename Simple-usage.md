Fetch latest leaderboard data:
```python
import requests
import json
import gzip

req = requests.get("https://raw.githubusercontent.com/kanaarima/akatsuki-alt-data/main/data/clan_stats/latest.json.gz")
data = json.loads(gzip.decompress(req.content))
print(json.dumps(data[0], indent=4))
```
Expected output:
```
{
    "name": "Akatsuki Quality Control",
    "tag": "",
    "id": 1,
    "statistics": {
        "std_rx": {
            "performance_points": 9483,
            "accuracy": 97.591668481135,
            "ranked_score": 147676290,
            "total_score": 515073145,
            "play_count": 4695,
            "first_places": 0,
            "pp_rank": 76,
            "score_rank": 203,
            "1s_rank": 0
        },
        "ctb_vn": {
            "performance_points": 23,
            "accuracy": 97.25199890136719,
            "ranked_score": 1343385,
            "total_score": 1343385,
            "play_count": 5,
            "first_places": 0,
            "pp_rank": 166,
            "score_rank": 225,
            "1s_rank": 0
        },
        "ctb_rx": {
            "performance_points": 90,
            "accuracy": 99.163860310421,
            "ranked_score": 1814740,
            "total_score": 1827370,
            "play_count": 7,
            "first_places": 0,
            "pp_rank": 104,
            "score_rank": 92,
            "1s_rank": 0
        },
        "overall": {
            "performance_points": 1199.5,
            "accuracy": 36.7509409616154,
            "ranked_score": 150834415,
            "total_score": 518243900,
            "play_count": 4707,
            "first_places": 0,
            "pp_rank": 153,
            "score_rank": 603,
            "1s_rank": 764
        }
    }
}
```