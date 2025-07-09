# 🛠️ Troubleshooting

| Issue | Possible Cause | Resolution |
|-------|----------------|------------|
| 401 Unauthorized | Expired/invalid token | Use a valid, non-expired token |
| All requests failing | Invalid API key or headers | Check API headers and payload structure |
| Counters not incrementing | Missing or wrong `switch` cases | Validate the `switch(res.status)` logic |
| High `p(99)` values | Some requests are very slow | Investigate server logs or DB bottlenecks |
