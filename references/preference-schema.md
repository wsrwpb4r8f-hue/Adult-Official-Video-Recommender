# Preference Data Schema

The following JSON is a suggested data structure. It does not mean the skill automatically has persistent storage.

```json
{
  "version": "1.0",
  "preferences": {
    "favorite_actors": [],
    "favorite_studios": [],
    "favorite_genres": [],
    "favorite_styles": [],
    "disliked_genres": [],
    "disliked_elements": []
  },
  "feedback": [],
  "settings": {
    "use_personal_preferences": true,
    "require_verified_official_links": true,
    "default_recommendation_count": 10
  }
}
```

## Data Principles

- Store only viewing feedback voluntarily provided by the user.
- Distinguish explicit preferences, inferred preferences, and one-time feedback.
- Allow users to review, update, and clear available records.
- If the runtime does not provide persistent storage or deletion capability, do not claim that data has been saved or deleted.
- Do not store age confirmation or sensitive identity documents in the preference profile.
