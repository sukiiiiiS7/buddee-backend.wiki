# System Interaction Flow

This page outlines each module's user action, the corresponding API calls or scripts, input/output fields, affected database collections, deployment status, and example responses for frontend integration.

---

## Overview Table

| Step | Description | API / Script | Input | Output Fields | DB Collection | Status | Example Response |
|------|-------------|--------------|-------|----------------|----------------|--------|------------------|
| 1 | Upload Avatar | POST /upload_avatar | avatar file | avatar_url | users | Deployed | { "avatar_url": "https://cdn.example.com/u1.png" } |
| 2 | Record Dream | combine_light_moisture.py | light, moisture, users.preferences | dream_type, mood_tag, health_score | plant_log | Deployed | { "dream_type": "sunny", "mood_tag": "happy", "health_score": 85.6 } |
| 3 | Generate Dream Dialogue | POST /generate_dream_dialogue | dream_type, light_level | mood_tag, dream text | — | Deployed | { "mood_tag": "hopeful", "text": "Sunlight fills my leaves..." } |
| 4 | View Logs and Status | GET /get_plant_log<br>GET /get_latest_status | plant_id | all dream logs / latest sensor state | plant_log | Deployed | { "light": 82.5, "moisture": 0.7, "timestamp": "..." } |
| 4a | View Dream Logs | GET /get_plant_log | plant_id | dream_type, mood_tag, health_score, etc. | plant_log | Deployed | { "dream_type": "sunny", "mood_tag": "happy" } |
| 4b | View Latest Sensor Status | GET /get_latest_status | plant_id | light, moisture, timestamp | plant_log | Deployed | { "light": 82.5, "moisture": 0.7, "timestamp": "..." } |
| 5 | Send Dream Chat | POST /chat/send_dream_chat | optional dream_text | neighbor_chat_log, notification_log | neighbor_chat_log, notification_log | Deployed | { "chat_id": "xyz", "status": "sent" } |
| 6 | Suggestion System | GET /get_suggestions (planned) | dream log, current status, user preferences | suggestion text, health score | — | In development | { "suggestion": "Move to sunlight", "score": 72 } |
| 7 | Leaf Health Scan | POST /leaf/scan | leaf image (file), light, moisture, user_id | label, image_score, env_bonus, health_score, recommendations | dream_record_log | Deployed | { "label": "Mild Wilt", "health_score": 71, "recommendations": "Watering delayed due to rain." } |
| 7a | Get Next Watering Date | GET /leaf/next_watering/{user_id} | user_id | predicted_next_watering_date, days_until_next_watering | — | Deployed | { "user_id": "S7test", "predicted_next_watering_date": "2025-06-17", "days_until_next_watering": 4 } |
| 8 | Achievement System | various GET / DELETE endpoints | — | achievement info, animation flags | achievement_log | Deployed | { "id": "DREAM001", "animated": true } |
| 9 | Lottery System | GET /draw_lottery<br>GET /get_lottery_history | user_id | reward label | lottery_log | Deployed | { "reward": "reward_label_001" } |
| 10 | Data Export | export_dream_records.py, export_users.py | — | JSON file | — | Deployed (Utility script) | { "dream_record_log_labeled": [...], "users": [...] } |

---

## Status Tags

| Status | Description |
|--------|-------------|
| Deployed | Available for frontend integration |
| In development | API or feature planned but not yet deployed |
| Not started | Feature not yet in development pipeline |

---

## API Usage Notes

- All API endpoints return JSON responses
- Use `user_id` and `plant_id` to distinguish user-plant relations
- All POST methods require `application/json` payload
- Frontend should expect lowercase keys with underscores (e.g., `health_score`)
- The `/leaf/scan` API integrates weather forecast using Open-Meteo and plant preferences to offer smart watering suggestions.
- The `/leaf/next_watering/{user_id}` endpoint is intended for frontend summary display, requiring no image input.

For detailed data structure (e.g. accepted `dream_type` values, health score scale), please refer to the data schema documentation.
