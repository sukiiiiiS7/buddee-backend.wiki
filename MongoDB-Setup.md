# MongoDB Setup for Grow AI

## Hosting Info
> Currently hosted and maintained by **S7**

API now deployed at: [https://growai-backend.onrender.com](https://growai-backend.onrender.com)

The MongoDB Atlas database is private and only accessible by the backend developer (S7).  
Other group members do **not** need direct access — instead, interaction happens through FastAPI endpoints.

---

## User Database (`user_data`)
- **Cluster**: `Cluster0`
- **Collections**:
  - `users`: stores `user_id`, `avatar_url`, preferences, and achievement points
  - `plant_log`: logs user actions on plants (e.g., watering, trimming)
  - `plant_profile`: maps each `plant_id` to its owning `user_id` (used for routing notifications)
  - `neighbor_chat_log`: stores dream messages sent between plants
    - Fields: `from_plant_id`, `to_plant_id`, `dream_text`, `timestamp`
  - `notification_log`: stores user notifications including:
    - Dream message alerts, system updates, or badge unlocks
    - Fields: `user_id`, `message`, `type`, `read`, `timestamp`
  - `achievement_log`: stores unlocked achievements with timestamps
  - `lottery_log`: stores lottery history (`reward_id`, `label`, `timestamp`)

---

## Light Sensor Database (`light_data`)
- **Collection**: `lux_records`
- **Used by**: `light-api` FastAPI server hosted on Render
- **Endpoints:**
  - `POST /lux` – uploads light sensor readings (from ESP32)
  - `GET /lux` – returns all stored readings (used for merging)

---

## Data Ingress from Hardware (ESP32)

The `lux_records` collection is updated using real-time data uploaded from a physical ESP32 board.

### Hardware Setup:

- Sensors:  
  - VM7700 Light Sensor (connected to GPIO 34)  
  - Analog Soil Moisture Sensor (connected to GPIO 35)  
- Display:  
  - 0.96" OLED via I2C (GPIO 21 SDA, GPIO 22 SCL)  
- Microcontroller: ESP32 Dev Module  
- Power: DC Buck Module or USB

The ESP32 script reads light level every 60 seconds and sends it via HTTP POST to:

```http
POST https://light-api-ccw0.onrender.com/lux
```
### Payload Example:
```json
{
  "lux": 98.5,
  "timestamp": "2025-05-28T17:12:43"
}
```
---

## Connection Details

> Group members do **not** need to set this up locally.  
> All credentials are stored privately in `.env_user` on S7’s machine.

---

## For Collaborators

If you’d like to try testing with real records:
- Just message me (S7) and I’ll send over the export files
- You can also use our FastAPI endpoints like `/upload_avatar` or `/draw_lottery/{user_id}` to simulate real data flow

---

## Week 6 Update – Achievement System + Lottery API Deployed

In addition to avatar and sensor modules, the following **gamified backend features** have now been deployed:

### New Achievement Endpoints:

| Method | Endpoint                                | Description                                      |
|--------|-----------------------------------------|--------------------------------------------------|
| GET    | `/check_achievements/{user_id}`         | Automatically unlock new achievements            |
| GET    | `/get_achievements/{user_id}`           | Return all unlocked achievements with metadata   |
| GET    | `/achievement_progress/{user_id}`       | Return progress bar info and eligibility to draw |
| POST   | `/draw_lottery/{user_id}`               | If user has ≥100 points, trigger a prize draw    |

### Reward Pool Logic:

Prizes are drawn randomly with weighted probability:

- `digital_stamp_A` – Common  
- `digital_stamp_B` – Uncommon  
- `full_physical_set` – Rare  
- `full_physical_set_seed` – Ultra Rare  

Results are saved to the `lottery_log` collection.

---

## Week 6 Add-on – Dream Messaging + Notification System

To enhance ambient interaction and poetic storytelling, we introduced:

### Dream Chat System
Plants can now send dream-like messages to each other:
- `POST /chat/send_dream_chat` – Sends a message from one plant to another
- `GET /chat/get_dream_chats/{plant_id}` – Retrieves all dreams received by a plant

If no dream text is provided, the backend will auto-generate poetic dream content.

### Notification System (Red Dot Logic)
When a plant receives a dream:
- The corresponding user (`to_plant_id` owner) gets a new `"dream"` notification
- Frontend can show a red dot until the message is read

**Endpoints:**
- `GET /chat/count_unread_dreams/{user_id}` – Number of unread dream notifications
- `GET /chat/get_dream_notifications/{user_id}` – Fetch unread dream messages
- `POST /chat/clear_dream_notifications/{user_id}` – Mark as read

Notifications are stored in `notification_log` with:
- `user_id`, `message`, `type`, `read`, `timestamp`

---

## Summary

- All key systems now connected to **MongoDB Atlas**
- Deployed backend: [`https://growai-backend.onrender.com`](https://growai-backend.onrender.com)
- Avatar, Achievement, Lottery, Dream Chat, and Light Sensor systems are active
- For help with testing, API docs are available or ask **S7**

---

## API Route Mapping by Module

To keep our backend organized, each group of endpoints is implemented in its own Python module:

| Endpoint Pattern                          | Module File            |
|-------------------------------------------|------------------------|
| `/upload_avatar`, `/get_avatar/...`       | `avatar_uploader.py`   |
| `/check_achievements/...`, `/draw_lottery`| `achievement_api.py`   |
| `/chat/send_dream_chat`, `/chat/...`      | `dream_chat_api.py`    |
| `/lux` (light sensor)                     | `main.py` or sensor API |

Each module is mounted into FastAPI using route prefixes.  
For example, all dream chat routes start with `/chat/` to group them under a clear namespace.

