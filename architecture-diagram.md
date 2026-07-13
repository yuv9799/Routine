# 🏗️ Architecture Diagram

```mermaid
graph TB
    subgraph "User Access"
        A[Desktop Browser] --> F[index.html]
        B[Mobile Browser] --> F
        C[PWA Installed App] --> F
    end

    subgraph "Frontend Application"
        F --> H[HTML Structure]
        F --> S[CSS Styles]
        F --> J[JavaScript Logic]
        
        H --> H1[Header & Navigation]
        H --> H2[Stats Dashboard]
        H --> H3[Period Info Bar]
        H --> H4[Timetable Table]
        H --> H5[Courses Section]
        H --> H6[Footer]
        
        J --> J1[Subject Modal]
        J --> J2[SW Registration]
        
        S --> S1[Responsive Design]
        S --> S2[Gradient Cards]
        S --> S3[Animations]
    end

    subgraph "PWA Support"
        M[manifest.json] --> F
        SW[sw.js] --> Caching
        Caching --> Offline[Offline Access]
        M --> Install[Install Prompt]
    end

    subgraph "External Resources"
        YT[YouTube Playlists] -.-> H5
        FA[Font Awesome CDN] --> F
        GF[Google Fonts CDN] --> F
    end

    subgraph "Data Flow"
        D1[Subject Data] --> J1
        D2[Faculty Info] --> J1
        D3[Room Numbers] --> J1
        D4[Playlist Links] --> H5
    end
```

## 📊 Data Flow Diagram

```mermaid
sequenceDiagram
    participant User
    participant UI as HTML Page
    participant JS as JavaScript
    participant SW as Service Worker
    participant Cache as Browser Cache

    User->>UI: Open index.html
    UI->>JS: Load scripts
    JS->>SW: Register Service Worker
    SW->>Cache: Cache static files
    Cache-->>SW: Files cached
    
    User->>UI: Click subject card
    UI->>JS: showDetails(event)
    JS->>JS: Extract subject name, time, day
    JS->>JS: Lookup subjectsData object
    JS-->>UI: Show modal with details
    
    User->>UI: Click YouTube playlist link
    UI->>UI: Open external playlist in new tab
    
    User->>UI: Install PWA prompt
    UI->>UI: Add to home screen
    UI-->>User: App icon on homescreen
```

## 🧩 Component Structure

```mermaid
graph LR
    subgraph "App Components"
        Header --> Logo[Logo + Nav]
        Header --> Avatar[User Avatar]
        
        Main --> TopBar[Page Title + Actions]
        Main --> Stats[Stats Grid]
        Main --> PeriodInfo[Period Headers]
        Main --> Timetable[Timetable Table]
        Main --> Courses[Course Cards Grid]
        Main --> Footer
        
        Timetable --> TimeSlots[P1-P6 Rows]
        Timetable --> Days[Mon-Fri Columns]
        TimeSlots --> SubjectCards[Subject Cards]
        SubjectCards --> Modal[Detail Modal]
        
        Courses --> CourseCard1[SE Card]
        Courses --> CourseCard2[MLC Card]
        Courses --> CourseCard3[DAA Card]
        Courses --> CourseCard4[DAAL Card]
        Courses --> CourseCard5[AI Card]
        Courses --> CourseCard6[OB Card]
        Courses --> CourseCard7[CN Card]
        Courses --> CourseCard8[CNL Card]
        
        CourseCard1 --> Playlist1[Playlist Links]
    end
```

## 📱 Responsive Layout Behavior

```mermaid
graph TD
    subgraph "Desktop > 768px"
        D1[Full header with nav text]
        D2[4-column stats grid]
        D3[Full day names in timetable]
        D4[3-column courses grid]
    end
    
    subgraph "Tablet 480-768px"
        T1[Compact header]
        T2[2-column stats grid]
        T3[Short day names]
        T4[1-column courses grid]
    end
    
    subgraph "Mobile < 480px"
        M1[Compact header + icons]
        M2[1-column stats grid]
        M3[Scrollable timetable]
        M4[1-column courses]
    end
    
    D1 --> T1
    D2 --> T2
    D3 --> T3
    D4 --> T4
    T1 --> M1
    T2 --> M2
    T3 --> M3
    T4 --> M4
```

## 🔄 PWA Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Loading
    
    Loading --> Online: Internet available
    Loading --> Offline: No internet
    
    Online --> Caching: SW installs
    Caching --> Ready: Files cached
    
    Offline --> ServingFromCache: SW serves cached files
    
    Ready --> Installed: User adds to home screen
    Ready --> Updated: New version available
    
    Installed --> Using: App opens from home screen
    Using --> OfflineMode: Lost connection
    
    OfflineMode --> OnlineMode: Regained connection
    
    Updated --> ReCaching: SW updates cache
    ReCaching --> Ready
```

## 🗄️ Data Structure

```javascript
// Subject Data Model
{
    "subjectName": {
        code: "SE",           // Short code
        faculty: "Dr. Name",  // Faculty name
        location: "Room XXX", // Room number
        type: "Theory|Lab"    // Class type
    }
}

// Timetable Cell Data
{
    day: "Monday",           // Day of week
    period: "P1",            // Period number
    time: "8:00–9:00 AM",   // Time slot
    subject: {               // Subject object
        name: "Software Engineering",
        code: "SE",
        faculty: "Dr. Raghunath Dey",
        room: "C25-A207"
    }
}

// Playlist Data
{
    title: "Playlist Name",
    url: "https://youtube.com/playlist?list=...",
    meta: "Description · X videos"
}