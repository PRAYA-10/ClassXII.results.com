# CBSE Class 12 Results Portal

A professional CBSE-style Class 12 result website built with HTML, CSS, and JavaScript, hosted on GitHub Pages.

## Features

### Login Page (index.html)
- Clean government-style interface with dark blue header (#003366)
- Logo placeholder on the left side
- Two input fields:
  - **Roll Number**: Text input for student roll number
  - **Date of Birth**: DD/MM/YYYY format with automatic formatting
- Form validation for both fields
- Submit button redirects to result.html with URL parameters
- Responsive design for mobile devices

### Result Page (result.html)
- Dynamic student data fetching from data.json using JavaScript Fetch API
- URL parameter parsing (roll number and DOB)
- Student information display:
  - Name
  - Roll Number
  - Date of Birth
  - Stream (PCM, PCB, PCMB)

### Marks Display
- Dynamically generated marks table with subjects loaded from JSON
- Automatic grade calculation based on marks:
  - **A1**: 91-100
  - **A2**: 81-90
  - **B1**: 71-80
  - **B2**: 61-70
  - **C1**: 51-60
  - **C2**: 41-50
  - **D**: 33-40
  - **F**: Below 33

### Result Calculation
- **Total Marks**: Sum of all subject marks
- **Percentage**: Total marks divided by number of subjects
- **Pass/Fail Logic**: FAIL if any subject has marks < 33, otherwise PASS
- **Division Classification**:
  - Distinction: ≥75%
  - First Division: ≥60%
  - Second Division: ≥50%
  - Third Division: <50%

### Design Features
- Professional government-style layout
- Dark blue header with centered logo
- Watermark "RESULT" text in background (CSS-based)
- Bordered marks table with hover effects
- Summary cards displaying key metrics
- Responsive grid layout for all screen sizes
- Mobile-friendly design

### Additional Features
- **Print Functionality**: "Print Result" button uses window.print() for PDF export
- **Back Button**: Easy navigation back to login page
- **Error Handling**: User-friendly error messages for invalid credentials
- **Loading State**: Spinner animation while loading student data
- **Data Security Note**: Static site suitable for demo purposes only

## File Structure

```
.
├── index.html          # Login page
├── result.html         # Result display page
├── data.json          # Student database (JSON format)
├── README.md          # This file
└── logo.png           # Placeholder logo (optional)
```

## Data Structure (data.json)

Each student record contains:
```json
{
  "rollNumber": "001",
  "dob": "15/03/2008",
  "name": "Student Name",
  "stream": "PCM",
  "marks": {
    "Physics": 92,
    "Chemistry": 88,
    "Mathematics": 95
  }
}
```

## Supported Streams

- **PCM**: Physics, Chemistry, Mathematics
- **PCB**: Physics, Chemistry, Biology
- **PCMB**: Physics, Chemistry, Mathematics, Biology

New subject combinations can be easily added without modifying the main code.

## How to Use

1. **Login Page**:
   - Enter any roll number from data.json (001-010)
   - Enter corresponding date of birth in DD/MM/YYYY format
   - Click "Check Result"

2. **Test Credentials**:
   - Roll: 001, DOB: 15/03/2008
   - Roll: 002, DOB: 22/07/2008
   - Roll: 003, DOB: 10/11/2007
   - (See data.json for complete list)

3. **Print Result**:
   - Click "Print Result" button
   - Use browser's print dialog (Ctrl+P / Cmd+P)
   - Save as PDF

## Customization

### Adding New Students
Edit `data.json` and add new student objects following the same structure:
```json
{
  "rollNumber": "011",
  "dob": "01/01/2008",
  "name": "New Student",
  "stream": "PCM",
  "marks": {
    "Physics": 85,
    "Chemistry": 90,
    "Mathematics": 88
  }
}
```

### Changing Colors
Edit the `--header-color` in CSS or modify the hex colors:
- Primary color: #003366 (Dark Blue)
- Accent color: #667eea (Purple)

### Adding Logo
Replace placeholder with actual logo:
1. Add `logo.png` to repository root
2. Update header HTML to reference actual logo

## Browser Compatibility

- Chrome/Chromium 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Important Notes

⚠️ **Security Warning**: This is a static, client-side application suitable **only for demonstration purposes**. 

For a real exam system, you would need:
- Server-side authentication
- Encrypted data storage
- HTTPS with SSL certificates
- Database (not JSON files)
- User access control and logging
- Data encryption
- Regular security audits

## Footer

All pages include a disclaimer: "This is a system-generated result for demonstration purposes only"

## License

Free to use and modify for educational and demonstration purposes.

## Support

For any issues or questions, please create an issue in the repository.
