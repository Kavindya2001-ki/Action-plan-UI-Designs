# Frontend Development Guide - Action Plan Management System

## Overview
This is a PHP-based Action Plan Management System for the University of Peradeniya. The frontend is built using Bootstrap 5, custom CSS, and vanilla JavaScript.

## Technology Stack

### Core Technologies
- **HTML5** - Semantic markup
- **CSS3** - Custom styling with modern features
- **JavaScript (ES5/ES6)** - Client-side interactivity
- **PHP** - Server-side rendering and templating
- **Bootstrap 5.x** - Responsive framework
- **Bootstrap Icons** - Icon library

### Frontend Libraries & Frameworks
- **Bootstrap 5** (`assets/bootstrap/css/bootstrap.min.css`)
- **Bootstrap Icons** (`assets/vendor/bootstrap-icons/`)
- **AOS (Animate On Scroll)** (`assets/vendor/aos/`)
- **GLightbox** - Lightbox gallery (`assets/vendor/glightbox/`)
- **Swiper** - Modern slider (`assets/vendor/swiper/`)
- **Isotope Layout** - Grid layout library (`assets/vendor/isotope-layout/`)



## Key Frontend Components

### 1. Reusable Header System
- **mainheader.php** - Dynamic header with session-based dashboard labels
- **header.php** - Navigation header component
- **footer.php** - Footer component

### 2. Styling Files
- **style1.css** - Primary custom styles
- **stylesheet.css** - Secondary custom styles
- **pop_up.css** - Modal/popup specific styles
- **assets/css/style.css** - Main asset styles

### 3. JavaScript Files
- **assets/js/main.js** - Core application logic
- **assets/js/pop_up.js** - Modal/popup functionality
- **pop_up.js** (root) - Additional popup scripts

## Dashboards & Pages

### Main Dashboards

#### 1. **Landing Page**
- **File**: `index.php`
- **Features**: 
  - Hero section with background slideshow
  - University branding
  - Login call-to-action
  - Responsive design

#### 2. **Overview Dashboard** (Main)
- **File**: `overview.php`
- **Route**: Primary landing after login
- **Features**:
  - User information display
  - Faculty/Department information
  - Quick Actions panel
  - Strategic Plan access (2026-2030)
  - Action Plan access (2022-2026, 2026-2030)
  - Role-based content (Admin/Head/User)

#### 3. **Admin Dashboard**
- **User Type**: 1 (Admin)
- **Label**: "Admin Dashboard"
- **Features**:
  - User management
  - Department management
  - Policy management
  - Full system access

#### 4. **Head Dashboard**
- **User Type**: 2 (Head of Department)
- **Label**: "Head Dashboard" or "{Faculty} - Dashboard"
- **Features**:
  - Department-level management
  - Activity tracking
  - Progress monitoring
  - Summary reports

#### 5. **User Dashboard**
- **User Type**: 3 (Regular User)
- **Label**: "User Dashboard" or "{Faculty} - Dashboard"
- **Features**:
  - Limited access
  - View-only for most features
  - Personal action items

### Strategic Plan Dashboards

#### 6. **Strategic Plan 2026-2030**
- **File**: `strategic_plan_2026_2030.php`
- **Features**:
  - Strategic plan viewing
  - Year-based filtering
  - Summary access
  - Action plan display

#### 7. **Action Plan 2022-2026**
- **File**: `action_plan_2022_2026.php`
- **Features**:
  - Period-specific action plans
  - Activity management
  - Progress tracking

#### 8. **Action Plan 2026-2030**
- **File**: `action_plan_2026_2030.php`
- **Features**:
  - Latest action plans
  - Activity management
  - Progress tracking

### Data Management Dashboards

#### 9. **Show Action Plan**
- **File**: `showAP.php`
- **Features**:
  - Strategic plan data grid
  - Year selection dropdown
  - Dynamic AJAX loading
  - Data visualization

#### 10. **Show Action Plan Progress**
- **File**: `showAPProgress.php`
- **Features**:
  - Progress tracking interface
  - Year-based filtering
  - Status updates
  - Completion metrics

#### 11. **Show Action Plan Data Grid**
- **File**: `showAP_DataGrid.php`
- **Features**:
  - Comprehensive data grid
  - Editable fields
  - Data export capability
  - Back navigation

#### 12. **Summary Dashboard (Head)**
- **File**: `summeryhead.php`
- **Features**:
  - Year-based summary selection
  - AJAX-powered data loading
  - Aggregated metrics
  - Department overview

### Management Dashboards

#### 13. **Set Action Plan Data Grid**
- **File**: `setAP_DataGrid.php`
- **Features**:
  - Data entry form
  - Validation
  - Grid configuration
  - Form submission to showAP_DataGrid.php

#### 14. **Add Progress Grid**
- **File**: `setAddProgressGrid.php`
- **Features**:
  - Progress update interface
  - Activity tracking
  - Status management
  - Back to dashboard button

#### 15. **Department Activities**
- **File**: `getDepartmentActivitysTr.php`
- **Features**:
  - Department-specific activities
  - Activity listing
  - Data retrieval

#### 16. **Master Activities**
- **File**: `getMasterActivitysTr.php`
- **Features**:
  - Master activity template
  - Activity configuration
  - Template management

### Connectivity Dashboards

#### 17. **Connectivity Dashboard**
- **File**: `connectivity.php`
- **HTML**: `connectivity.html`
- **Features**:
  - System connectivity status
  - Integration monitoring

#### 18. **Show Dean Dashboard**
- **File**: `showDeanTr.php`
- **Features**:
  - Dean-level overview
  - Faculty-wide metrics
  - Administrative controls

### Administrative Pages

#### 19. **Add User Dashboard**
- **File**: `add_user.php`
- **Access**: Admin & Head only
- **Features**:
  - User creation form
  - Role assignment
  - Password management

#### 20. **Add Department Dashboard**
- **File**: `add_department.php`
- **Features**:
  - Department creation
  - Back to dashboard button
  - Form validation

#### 21. **Add Policy Dashboard**
- **File**: `add_policy.php`
- **Features**:
  - Policy management
  - Back to dashboard button
  - Policy configuration

#### 22. **Add Activity Dashboard**
- **File**: `addActivity.php`
- **Backend**: `addActivityDB.php`
- **Features**:
  - Activity creation
  - Database persistence
  - Activity tracking

### User Management Pages

#### 23. **Change Password**
- **File**: `changePass.php`
- **Backend**: `changePasswdDB2.php`
- **Features**:
  - Secure password update
  - Validation
  - User authentication

#### 24. **Login Dashboard**
- **File**: `login.php`
- **Controller**: `loginc.php`
- **Features**:
  - User authentication
  - Session management
  - Redirect to overview.php or dashboard.php

## Responsive Design

### Breakpoints
- **Mobile**: < 700px
- **Tablet**: 768px
- **Desktop**: > 768px

### Mobile Optimizations
- Flex direction changes
- Font size adjustments
- Padding/spacing modifications
- Dropdown positioning
- Touch-friendly buttons

## CSS Architecture

### Custom Styling Patterns
```css
/* Panel Components */
.panel {
    background: #fff;
    border-radius: 10px;
    padding: 20px;
    box-shadow: 0 8px 24px rgba(15,15,15,0.06);
}

/* Button Icons */
.btn-ico {
    display: flex;
    align-items: center;
    gap: 8px;
}

/* Action Dropdowns */
.action-dropdown .menu {
    position: absolute;
    background: #fff;
    padding: 8px;
    border-radius: 8px;
    box-shadow: 0 8px 18px rgba(0,0,0,0.12);
}
```

## JavaScript Patterns

### AJAX Data Loading
```javascript
function showAPTable(str) {
    if (str == "") {
        document.getElementById("txtHint").innerHTML = "";
        return;
    }
    var xmlhttp = new XMLHttpRequest();
    xmlhttp.onreadystatechange = function() {
        if (this.readyState == 4 && this.status == 200) {
            document.getElementById("txtHint").innerHTML = this.responseText;
        }
    };
    xmlhttp.open("GET", "getsummeryValueshead2.php?q=" + str, true);
    xmlhttp.send();
}
```

### Form Validation
- Client-side validation using JavaScript
- Server-side validation in PHP
- Required field checks
- Data type validation

## Session Management

### Session Variables
- `$_SESSION['user_name']` - Username
- `$_SESSION['user_type']` - User role (1=Admin, 2=Head, 3=User)
- `$_SESSION['faculty']` - Faculty name
- `$_SESSION['department']` - Department name
- `$_SESSION['fid']` - Faculty ID
- `$_SESSION['did']` - Department ID
- `$_SESSION['year']` - Selected year

## Navigation Structure

### Main Navigation Flow
```
Login (login.php)
    ↓
Overview Dashboard (overview.php)
Strategic Plan 2026-2030
Action Plan 2022-2026
Action Plan 2026-2030
Add User (Admin/Head only)
change Password


### Back Navigation
- Dynamic back button in header
- Uses HTTP_REFERER when available
- Falls back to overview.php
- Hidden on overview.php itself

## Color Scheme

### Primary Colors
- **University Red**: `#b11217`
- **Dark Blue**: `#0c3c53`
- **Dark Blue Hover**: `#093040`

### Background Colors
- **Body Background**: `#f6f8fb`
- **Panel Background**: `#fff`
- **Light Background**: `#f0f0f0`

### Text Colors
- **Primary Text**: Default (dark)
- **Muted Text**: `#ddd`, `#999`

## Icons

### Bootstrap Icons Usage
- `bi-person-plus` - Add User
- `bi-lock` - Change Password
- `bi-journal-bookmark-fill` - Strategic Plan
- `bi-list-check` - Action Plan
- `bi-journal-text` - Short Summary
- `bi-card-list` - Show Plans

## Forms & Inputs

### Form Styling
- Bootstrap form controls
- Custom validation
- Consistent spacing
- Clear error messages

### Input Types
- Text inputs
- Dropdowns (select)
- Date pickers
- Textareas
- File uploads

## Data Visualization

### Table Grids
- Responsive tables
- Bootstrap table classes
- Custom styling
- Sortable columns
- Editable cells

### Dynamic Content Loading
- AJAX-based updates
- Real-time data refresh
- Loading indicators
- Error handling

## Best Practices

### Development Guidelines
1. **Use Bootstrap classes** for consistency
2. **Follow naming conventions** (camelCase for JS, kebab-case for CSS)
3. **Test responsive layouts** at all breakpoints
4. **Validate forms** on both client and server
5. **Use semantic HTML** for accessibility
6. **Optimize images** for web performance
7. **Comment complex logic** in JavaScript
8. **Keep CSS organized** by component

### Performance Optimization
- Minified CSS/JS in production
- Lazy loading for images
- AJAX for dynamic content
- Browser caching
- Compressed assets

### Security Considerations
- Session-based authentication
- CSRF protection
- XSS prevention (htmlspecialchars)
- SQL injection prevention (prepared statements)
- Input validation and sanitization

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## File Naming Conventions

### PHP Files
- Lowercase with underscores: `show_ap.php`
- CamelCase for some: `addActivity.php`, `changePass.php`
- Database operations: `*DB.php` (e.g., `addActivityDB.php`)

### CSS Files
- Lowercase: `stylesheet.css`, `style1.css`
- Hyphenated: `pop_up.css`

### JavaScript Files
- Lowercase: `main.js`
- Hyphenated: `pop_up.js`

## Future Enhancements

### Potential Improvements
- [ ] Migrate to modern JS framework (React/Vue)
- [ ] Implement real-time updates with WebSockets
- [ ] Add dark mode support
- [ ] Improve accessibility (WCAG 2.1 AA)
- [ ] Add data visualization charts
- [ ] Implement progressive web app (PWA)
- [ ] Add export functionality (PDF, Excel)
- [ ] Enhance mobile experience
- [ ] Add unit tests for JavaScript
- [ ] Implement CSS preprocessor (SCSS/LESS)

## Getting Started

### Prerequisites
- XAMPP/WAMP server
- PHP 7.4+
- MySQL database
- Modern web browser

### Installation
1. Clone/copy project to `htdocs` folder
2. Import database schema
3. Configure `dbCon.php` with database credentials
4. Access via `http://localhost/uop projects/uop projects/Action plan ui/`
5. Login with credentials

### Development Workflow
1. Make changes to PHP/CSS/JS files
2. Refresh browser to see changes
3. Test across different browsers
4. Test responsive layouts
5. Validate forms and AJAX calls
6. Check console for errors
7. Clear cache if needed

## Support & Documentation

### Key Files for Reference
- `mainheader.php` - Header component documentation
- `overview.php` - Main dashboard structure
- `assets/css/style.css` - CSS guidelines
- `assets/js/main.js` - JavaScript patterns

### Debugging
- Enable PHP error reporting in development
- Use browser developer tools
- Check Network tab for AJAX calls
- Inspect Elements for CSS issues
- Console log for JavaScript debugging


