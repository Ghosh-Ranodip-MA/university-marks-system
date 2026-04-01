# UEMMARKS — University Examination and Grading System

**UEMMARKS** is a premium, single-file web application designed to manage and visualize academic results for the University of Engineering and Management (UEM). It captures student data via CSV uploads, calculates SGPA based on specific academic weighting, and provides comprehensive performance analytics for both faculty and students.

### Developer Information
- **Developed By:** Ranodip Ghosh
- **Roll Number:** 35
- **Stream:** CSE(DS)
- **Enrollment ID:** 12024002037058

### Demo Link
[Live Website](https://results-inky.vercel.app/)

---

### Core Features

- **Double-Authenticated Portal**: Independent login workflows for Faculty and Students.
- **CSV Data Management**: Faculty can upload batch-wise student marks, which are automatically parsed and analyzed locally.
- **Automated SGPA Calculation**: Real-time computation using fixed credit weights (Total Credits: 26.0).
- **Comprehensive Results Table**: Grouped, filtered, and sorted views of student performance.
- **In-Depth Performance Analytics**: 
  - Subject-wise bar charts.
  - Automated Pass/Fail badge logic.
  - Performance tier classification (Outstanding, Excellent, etc.).
- **Local Persistence**: All data is securely stored in the browser's `localStorage` for offline-capable sessions without backend dependency.
- **Export Capabilities**: Instant CSV downloads for multi-batch faculty reports and individual student grade cards.

### Tech Stack
- **Structure**: Semantic HTML5
- **Styling**: Vanilla CSS3 (Rajdhani & DM Sans typography)
- **Logic**: Modern ECMAScript (Vanilla JavaScript)

### How to Run
Simply open `index.html` in any modern web browser or serve via a local static server:
```bash
npx http-server ./ -p 8080
```
Then navigate to `http://localhost:8080`.
