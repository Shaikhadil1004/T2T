# Trash2Treasure - Project Structure

This document outlines the organized folder structure of the Trash2Treasure project.

## Directory Structure

```
T2T-main/
├── public/                    # Frontend - HTML and PHP pages (entry points)
│   ├── index.html             # Homepage
│   ├── login.html             # Login page
│   ├── signup.html            # User signup page
│   ├── dashboard.html         # User dashboard
│   ├── contact.html           # Contact page
│   ├── about.html             # About page
│   ├── Service.html           # Services page
│   ├── creadit.html           # Credit system page
│   └── [other HTML/PHP pages]
│
├── backend/                   # Backend - PHP business logic and processing
│   ├── connection.php         # Database connection
│   ├── login.php              # Login processing
│   ├── signup.php             # Signup processing
│   ├── newfcombdash_1.php     # User dashboard logic
│   ├── newsellpage.php        # Sell item page
│   ├── newbuypage_appip.php   # Buy items page
│   ├── sellpage.php           # Sell page processing
│   ├── mailsend.php           # Email sending
│   ├── verifyotp.php          # OTP verification
│   └── [other PHP backend files]
│
├── assets/                    # Static assets
│   ├── css/                   # Stylesheets
│   │   ├── style.css
│   │   ├── login.css
│   │   ├── signup.css
│   │   ├── styleforbuypage.css
│   │   ├── sellpage_css.css
│   │   └── shubham1.css
│   │
│   ├── js/                    # JavaScript files
│   │   ├── script.js
│   │   ├── addtocart.js
│   │   ├── otp_verify.js
│   │   └── newaddtocart.js
│   │
│   ├── images/                # Image files
│   │   ├── logo.png
│   │   ├── icons/
│   │   ├── backgrounds/
│   │   └── [various product images, UI images, etc.]
│   │
│   └── vendor/                # Third-party libraries (if needed)
│
├── config/                    # Configuration files
│   └── connection.php         # Database connection configuration
│
├── docs/                      # Documentation
│   ├── README.md              # Project documentation
│   ├── License free.txt       # Free license
│   └── License premium.txt    # Premium license
│
├── index.php                  # Root entry point (redirects to public/index.html)
└── PROJECT_STRUCTURE.md       # This file

```

## Key Features of This Structure

1. **Separation of Concerns**
   - `public/` - All user-facing pages and entry points
   - `backend/` - Server-side logic and processing
   - `assets/` - Static resources (CSS, JS, images)
   - `config/` - Configuration and database settings

2. **Security**
   - Database connection is in `config/` folder (away from public access)
   - Backend PHP files in `backend/` folder are clearly organized
   - Static assets in `assets/` folder are properly separated

3. **Maintainability**
   - Easy to locate and update specific file types
   - Clear organization makes it easier for team collaboration
   - Easier to identify dependencies and relationships

4. **Scalability**
   - Easy to add new pages or features
   - Can easily expand each section as the project grows
   - Clear naming conventions for files

## Important Notes

### File Path Updates
All file references have been automatically updated to work with this new structure:
- CSS links point to `../assets/css/`
- JavaScript references point to `../assets/js/`
- Image sources point to `../assets/images/`
- Backend form actions point to `../backend/`
- Config includes point to `../config/`

### Accessing the Application
1. Place the entire `T2T-main` folder in your web server's root directory
2. Access via: `http://localhost/T2T-main/public/index.html`
3. Or use the root index.php: `http://localhost/T2T-main/`

### Database Setup
Before running the application:
1. Create a MySQL database for the project
2. Update `config/connection.php` with your database credentials
3. Import any SQL schema files if available

### Additional Recommendations
- Consider creating a `.gitignore` file to exclude config with credentials
- Create an `.htaccess` file for URL rewriting if needed
- Consider creating separate subdirectories for product images, user uploads, etc.

