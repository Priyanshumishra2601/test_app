# Flutter Sample Task

## Project: Real-Time Event Management System with Offline Sync + Role-Based Access + Media Upload

### Objective
Create a full-stack Flutter application with:
- A Flutter frontend  
- A backend using Firebase or Supabase (candidate’s choice)  
- Real-time updates  
- Image/video upload  
- Offline support  
- Role-based permissions (Admin vs User)  
- Complex UI states & animations  

This tests deep Flutter and backend integration skills.

---

## Core Features

### 1. Authentication (Email/Password + Social Login)
Users can sign up/login using:
- Email + Password (mandatory)  
- Google Sign-In (optional bonus)

**Admin assignment**
- If email ends with `@admin.com`, role = admin  
- Otherwise role = user  

---

### 2. Event Management Module
Users see events in three categories:
- Upcoming Events  
- Ongoing Events  
- Completed Events  

**Event Fields**
```
id  
title  
description  
location  
startTime  
endTime  
createdBy  
images: []  
videoUrl (optional)  
attendeesCount  
status (upcoming / ongoing / completed)
```

**Admin-only permissions**
Admins can:
- Create event  
- Edit event  
- Delete event  
- Upload multiple images  
- Upload short video clips (max 15 sec)

---

### 3. Media Upload (Hardest Part)
Use Firebase Storage or Supabase Storage.

Upload requirements:
- Multiple images (at least 3)  
- Optional short video (max 15 sec, compressed)

Compression:
- Images < **300 KB** each  
- Video < **5 MB**

UI Requirements:
- Real-time upload progress  
- Thumbnail previews  

---

### 4. Real-Time Updates
Whenever an admin:
- Creates an event  
- Updates an event  
- Deletes an event  

All logged-in users must see updates instantly via:
- Firestore snapshots **or**  
- Supabase realtime channels  

Real-time support is essential.

---

### 5. Event Detail Screen (Advanced UI)
Displays:
- Image carousel  
- Video player (if any)  
- Event countdown timer  
- "Mark Interested" button  

---

## Technical Requirements

### Frontend
- Flutter 3.x  
- State Management: **Riverpod or Bloc (mandatory)**  
- Hive / SQLite for caching  
- `image_picker` or `file_picker`  
- `video_compress` or `ffmpeg_kit_flutter`  

### Backend (choose ONE)

---

### Option 1: Firebase
- Firebase Auth  
- Firestore  
- Firebase Storage  
- Firebase Cloud Messaging  

---

### Option 2: Supabase
- Supabase Auth  
- Realtime Database  
- Supabase Storage  
- Edge Functions  
- Row-Level Security  

---

## Deliverables
Candidate must submit:

1. Complete Flutter project  
2. Firebase/Supabase backend configuration  
3. README containing:
   - Setup instructions  
   - Architecture overview  
   - State management explanation  
   - Offline sync logic  
4. 1–2 min screen recording showing:
   - Login  
   - Real-time updates  
   - Media upload  
   - Offline mode  
   - Admin actions  
   - Analytics screen  
