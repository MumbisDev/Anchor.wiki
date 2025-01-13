
## Features List / MVP

### 1. **Habits Management**

- **Create**: Add new habits to track.
- **Read**: View the list of tracked habits, including progress and statistics.
- **Update**: Edit habit details, such as the name, description, or target frequency.
- **Delete**: Remove a habit from the tracking list.

### 2. **Daily Entries (Compound Meter)**

- **Create**: Log daily entries with notes on how you improved that day.
- **Read**: View a history of daily improvement entries.
- **Update**: Edit past entries for corrections or additional details.
- **Delete**: Remove an entry if needed.

### 3. **Statistics and Progress Tracking**

- **Create**: Automatically update stats (e.g., level-ups, compound meter progress) based on user actions.
- **Read**: Display stats like habit streaks, levels, and compound meter progress.
- **Update**: Adjust stats when habits are marked as completed or entries are modified.
- **Delete**: Reset stats or remove specific progress entries if necessary.

### 4. **User Profile**

- **Create**: Register a user account with basic details.
- **Read**: View user profile, including overall achievements and personalized stats.
- **Update**: Modify profile details or reset preferences.
- **Delete**: Delete the account and associated data.

## Endpoints

### 1. Habits

#### GET api/habits/user/:user_id 
View all habits for a user.
```javascript
RES: json [
  {
    "id": 1,
    "user_id": 1,
    "name": "Daily Meditation",
    "description": "15 minutes mindfulness practice",
    "target_frequency": 7,
    "streak": 5,
    "level": 3,
    "icon_url": "https://example.com/meditation-icon.jpg",
    "created_at": "2025-01-01T10:00:00Z",
    "updated_at": "2025-01-12T10:00:00Z"
  }
]
```

#### GET api/habits/:id
View details of a specific habit.
```javascript
RES: json {
  "id": 1,
  "user_id": 1,
  "name": "Daily Meditation",
  "description": "15 minutes mindfulness practice",
  "target_frequency": 7,
  "streak": 5,
  "level": 3,
  "icon_url": "https://example.com/meditation-icon.jpg",
  "created_at": "2025-01-01T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### POST api/habits
Create a new habit.
```javascript
REQ: json {
  "name": "Daily Meditation",
  "description": "15 minutes mindfulness practice",
  "target_frequency": 7,
  "icon_url": "https://example.com/meditation-icon.jpg"
}

RES: json {
  "id": 1,
  "user_id": 1,
  "name": "Daily Meditation",
  "description": "15 minutes mindfulness practice",
  "target_frequency": 7,
  "streak": 0,
  "level": 1,
  "icon_url": "https://example.com/meditation-icon.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### PUT api/habits/:id
Update a habit.
```javascript
REQ: json {
  "name": "Morning Meditation",
  "description": "20 minutes mindfulness practice",
  "target_frequency": 5,
  "icon_url": "https://example.com/new-meditation-icon.jpg"
}

RES: json {
  "id": 1,
  "user_id": 1,
  "name": "Morning Meditation",
  "description": "20 minutes mindfulness practice",
  "target_frequency": 5,
  "streak": 5,
  "level": 3,
  "icon_url": "https://example.com/new-meditation-icon.jpg",
  "created_at": "2025-01-01T10:00:00Z",
  "updated_at": "2025-01-12T11:00:00Z"
}
```

#### DELETE api/habits/:id
Delete a habit.
```javascript
RES: json {
  "message": "Successfully deleted habit"
}
```

### 2. Daily Entries

#### GET api/entries/user/:user_id
View all daily entries for a user.
```javascript
RES: json [
  {
    "id": 1,
    "user_id": 1,
    "habit_id": 1,
    "improvement_note": "Maintained focus for the full session",
    "compound_meter_increment": 1.0,
    "image_url": "https://example.com/entry-image.jpg",
    "created_at": "2025-01-12T10:00:00Z",
    "updated_at": "2025-01-12T10:00:00Z"
  }
]
```

#### GET api/entries/:id
Get a specific daily entry.
```javascript
RES: json {
  "id": 1,
  "user_id": 1,
  "habit_id": 1,
  "improvement_note": "Maintained focus for the full session",
  "compound_meter_increment": 1.0,
  "image_url": "https://example.com/entry-image.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### POST api/entries
Create a daily entry.
```javascript
REQ: json {
  "user_id": 1,
  "habit_id": 1,
  "improvement_note": "Maintained focus for the full session",
  "compound_meter_increment": 1.0,
  "image_url": "https://example.com/entry-image.jpg"
}

RES: json {
  "id": 1,
  "user_id": 1,
  "habit_id": 1,
  "improvement_note": "Maintained focus for the full session",
  "compound_meter_increment": 1.0,
  "image_url": "https://example.com/entry-image.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### PUT api/entries/:id
Update a daily entry.
```javascript
REQ: json {
  "improvement_note": "Maintained focus for 25 minutes",
  "compound_meter_increment": 1.2,
  "image_url": "https://example.com/updated-entry-image.jpg"
}

RES: json {
  "id": 1,
  "user_id": 1,
  "habit_id": 1,
  "improvement_note": "Maintained focus for 25 minutes",
  "compound_meter_increment": 1.2,
  "image_url": "https://example.com/updated-entry-image.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T11:00:00Z"
}
```

#### DELETE api/entries/:id
Delete a daily entry.
```javascript
RES: json {
  "message": "Successfully deleted entry"
}
```

### 3. Stats

#### GET api/stats/user/:user_id
View user statistics.
```javascript
RES: json {
  "id": 1,
  "user_id": 1,
  "total_habits_completed": 150,
  "compound_meter": 75.5,
  "xp": 1500,
  "level": 5,
  "created_at": "2025-01-01T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### POST api/stats
Create initial stats for a new user.
```javascript
REQ: json {
  "user_id": 1
}

RES: json {
  "id": 1,
  "user_id": 1,
  "total_habits_completed": 0,
  "compound_meter": 0.0,
  "xp": 0,
  "level": 1,
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### PUT api/stats/:id
Update user statistics.
```javascript
REQ: json {
  "total_habits_completed": 151,
  "compound_meter": 76.5,
  "xp": 1600
}

RES: json {
  "id": 1,
  "user_id": 1,
  "total_habits_completed": 151,
  "compound_meter": 76.5,
  "xp": 1600,
  "level": 5,
  "created_at": "2025-01-01T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### DELETE api/stats/:id
Reset user statistics.
```javascript
RES: json {
  "message": "Successfully reset stats"
}
```

### 4. Users

#### POST api/auth/signup
Register a new user.
```javascript
REQ: json {
  "username": "mindful_user",
  "email": "user@example.com",
  "password": "securePassword123",
}

RES: json {
  "id": 1,
  "username": "mindful_user",
  "email": "user@example.com",
  "profile_picture_url": null,
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z"
}
```

#### POST api/auth/login
Login user.
```javascript
REQ: json {
  "email": "user@example.com",
  "password": "securePassword123"
}

RES: json {
  "id": 1,
  "username": "mindful_master",
  "email": "user@example.com",
  "token": "eyJhbGc..."
}
```

#### GET api/auth/logout
Logout user.
```javascript
RES: json {
  "message": "User logged out"
}
```

#### GET api/users/:id
Get user profile.
```javascript
RES: json {
  "id": 1,
  "username": "mindful_user",
  "email": "user@example.com",
  "profile_picture_url": "https://example.com/profile.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T10:00:00Z",
   "stats": {
        "compound_meter": 5.5,
        "created_at": "2025-01-13T04:45:37.469109",
        "id": 1,
        "level": 2,
        "total_habits_completed": 15,
        "updated_at": "2025-01-13T04:45:37.469114",
        "user_id": 1,
        "xp": 150
    }
}
```

#### PUT api/users/:id
Update user profile.
```javascript
REQ: json {
  "username": "mindful_master",
  "email": "new.email@example.com",
  "profile_picture_url": "https://example.com/new-profile.jpg"
}

RES: json {
  "id": 1,
  "username": "mindful_master",
  "email": "new.email@example.com",
  "profile_picture_url": "https://example.com/new-profile.jpg",
  "created_at": "2025-01-12T10:00:00Z",
  "updated_at": "2025-01-12T11:00:00Z"
}
```

#### DELETE api/users/:id
Delete user account.
```javascript
RES: json {
  "message": "Successfully deleted user account and all associated data"
}
```
