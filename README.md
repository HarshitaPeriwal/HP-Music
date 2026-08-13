# 🎵 HPMusics

<div align="center">

### Music That Understands Your Mood

A smart Android application that recommends songs based on your current mood using the Spotify Web API, delivering personalized music discovery in real time.

![Android](https://img.shields.io/badge/Platform-Android-success)
![Kotlin](https://img.shields.io/badge/Kotlin-100%25-orange)
![Spotify API](https://img.shields.io/badge/API-Spotify-green)
![Status](https://img.shields.io/badge/Status-Completed-blue)

</div>

---

## 📖 Overview

Finding the right song can often take longer than listening to it.

Most music applications require users to manually search through endless playlists, genres, and recommendations before finding music that matches their mood.

**HPMusics** solves this problem by allowing users to simply select how they feel. The application instantly fetches personalized music recommendations using Spotify's vast music catalog and delivers songs that align with the user's emotions.

Whether you're feeling:

😊 Happy
💔 Sad
❤️ Romantic
⚡ Energetic

HPMusics helps you discover the perfect soundtrack for the moment.

---

## 🎯 Problem Statement

Music has a strong emotional connection with people, yet finding songs that match a specific mood can be time-consuming and frustrating.

### Challenges

* Endless scrolling through playlists
* Generic recommendations
* Time-consuming song discovery
* Lack of emotion-driven personalization
* Information overload from large music libraries

Users want a faster and more intuitive way to discover music that reflects how they feel right now.

---

## 💡 Solution

HPMusics introduces a simple mood-based recommendation system.

Instead of searching for songs manually:

1. Select your mood.
2. The app converts the mood into a Spotify search query.
3. Spotify API returns relevant tracks.
4. Users instantly receive personalized recommendations.

The result is a seamless music discovery experience powered by real-time Spotify data.

---

## ✨ Features

### 🎭 Mood-Based Music Discovery

Choose from multiple moods:

* Happy
* Sad
* Romantic
* Energetic
* Relaxed
* Motivational

### 🎵 Real-Time Song Recommendations

* Live data from Spotify
* Updated song results
* Dynamic recommendations

### 🔍 Built-in Search

* Search songs quickly
* Discover artists and tracks

### 🎨 Modern User Experience

* Clean UI
* Smooth navigation
* Interactive animations
* Minimal learning curve

### 📱 Responsive Android Design

* Optimized layouts
* RecyclerView integration
* Fast loading experience

---

## 🛠️ Tech Stack

| Technology      | Purpose                     |
| --------------- | --------------------------- |
| Kotlin          | Application Logic           |
| XML             | User Interface Design       |
| Retrofit        | API Communication           |
| Spotify Web API | Music Recommendation Engine |
| RecyclerView    | Dynamic Song Lists          |
| ViewBinding     | Efficient View Management   |
| Android Studio  | Development Environment     |

---

## 🏗️ Application Architecture

```text
User Mood Selection
        │
        ▼
 Mood Processing
        │
        ▼
 Spotify API Request
        │
        ▼
 Song Retrieval
        │
        ▼
 RecyclerView Display
        │
        ▼
 User Interaction
```

---

## 📱 User Flow

```text
Splash Screen
      │
      ▼
 Home Screen
      │
      ▼
 Select Mood
      │
      ▼
 Fetch Songs from Spotify
      │
      ▼
 Display Recommendations
      │
      ▼
 Explore & Enjoy Music
```

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/HPMusics.git
```

### Open Project

```bash
Open Android Studio
→ Open Existing Project
→ Select HPMusics Folder
```

### Configure Spotify API

Create a Spotify Developer Application:

1. Visit Spotify Developer Dashboard
2. Create an application
3. Generate:

   * Client ID
   * Client Secret

Add credentials to your configuration file.

### Run Application

```bash
Build → Run App
```

---

## 🔥 Spotify API Integration

HPMusics uses Spotify's Web API to:

* Convert moods into search keywords
* Retrieve songs in real time
* Fetch album artwork
* Display artist information
* Generate personalized recommendations

### Example Flow

```text
Mood: Happy
       ↓
Keyword: Happy Songs
       ↓
Spotify API Request
       ↓
Track List Returned
       ↓
Display Results
```

---

## 🎨 Design Philosophy

### Color Theme

💗 Pink

* Emotion
* Warmth
* Connection

🤍 White

* Simplicity
* Clean Experience
* Minimal Distraction

Together they create an engaging and emotionally expressive interface.

---

## 📸 Screenshots

Add screenshots here:

| Splash Screen | Mood Selection | Song Recommendations |
| ------------- | -------------- | -------------------- |
| Screenshot    | Screenshot     | Screenshot           |

---

## 🚧 Current Limitations

* Requires an internet connection
* Spotify access token expiration handling
* Limited to Spotify's available content

---

## 🔮 Future Enhancements

### 🎤 Voice-Based Mood Input

Allow users to speak their mood instead of selecting it manually.

### 🤖 AI Mood Detection

Detect emotions through:

* Facial expressions
* Voice analysis
* Typing patterns

### 🌙 Dark Mode

Provide a modern dark theme experience.

### ❤️ Favorites Playlist

Save and revisit favorite songs.

### 📥 Offline Support

Cache recommendations for offline access.

---

## 📊 Project Highlights

✅ Real-Time Spotify Integration

✅ Mood-Based Recommendation Engine

✅ Modern Android UI/UX

✅ API Consumption Using Retrofit

✅ RecyclerView Implementation

✅ Kotlin-Based Architecture

---

## 👩‍💻 Developer

**Harshita Periwal**

Android Developer | Kotlin Enthusiast | UI/UX Explorer

Passionate about building user-centric applications that combine technology with meaningful experiences.

---

## ⭐ Support

If you found this project interesting, please consider giving it a ⭐ on GitHub.

It motivates me to continue building and sharing innovative projects.

---

### 🎵 Because every mood deserves the perfect soundtrack.
