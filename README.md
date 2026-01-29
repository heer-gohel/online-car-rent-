# Car Rental System

A comprehensive PHP-based car rental management system with customer and admin interfaces.

## Features

### Customer Features
- User registration and login
- Browse available cars with filtering options
- View detailed car information
- Book cars with date selection
- View booking history
- Manage profile
- Cancel bookings

### Admin Features
- Dashboard with statistics
- Manage cars (add, edit, delete)
- Manage bookings (confirm, cancel)
- View all users
- System overview

### Technical Features
- Responsive design with Bootstrap 5
- Secure password hashing
- Session-based authentication
- PDO database connections
- Image uploads
- Real-time price calculation
- Date validation
- Search and filtering

## Requirements

- PHP 7.4 or higher
- MySQL 5.7 or higher
- Apache/Nginx web server
- XAMPP (for local development)

## Installation

### 1. Setup Database
1. Start XAMPP and start Apache and MySQL services
2. Open phpMyAdmin (http://localhost/phpmyadmin)
3. Import the `database_setup.sql` file to create the database and tables

### 2. Configure Application
1. Copy the project files to `htdocs/car rent shop/` (XAMPP) or your web server directory
2. Update database configuration in `config/database.php` if needed:
   ```php
   private $host = 'localhost';
   private $db_name = 'car_rental_db';
   private $username = 'root';
   private $password = '';
   ```

### 3. Set File Permissions
Ensure the following directories are writable:
- `uploads/`
- `images/cars/`

### Access the Application
- Main landing page: http://localhost/car%20rent%20shop/landing.php
- Registered users: http://localhost/car%20rent%20shop/index.php
- Admin login: Use the default admin account
  - Email: admin@carrental.com
  - Password: password

## Directory Structure

```
car rent shop/
├── admin/                  # Admin panel files
│   ├── dashboard.php
│   ├── manage_cars.php
│   ├── manage_bookings.php
│   └── manage_users.php
├── customer/               # Customer panel files
│   ├── dashboard.php
│   ├── profile.php
│   └── cancel_booking.php
├── config/                 # Configuration files
│   ├── database.php
│   └── config.php
├── classes/                # PHP classes
│   ├── User.php
│   ├── Car.php
│   └── Booking.php
├── includes/               # Common includes
│   ├── header.php
│   └── footer.php
├── assets/                 # Static assets
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── script.js
├── images/                 # Image files
│   └── cars/
├── uploads/                # Upload directory
├── database_setup.sql      # Database setup script
├── index.php              # Homepage
├── login.php              # Login page
├── register.php           # Registration page
├── cars.php               # Cars listing
├── car_details.php        # Car details
├── book_car.php           # Booking form
├── logout.php             # Logout script
└── README.md              # This file
```

## Database Schema

### Users Table
- User authentication and profile management
- Roles: admin, customer

### Cars Table
- Vehicle information
- Pricing and availability
- Image references

### Bookings Table
- Reservation management
- Status tracking
- Payment status

### Payments Table
- Payment transaction records

## Usage

### For Customers
1. Register an account or login
2. Browse available cars
3. Filter by type, transmission, fuel type
4. View car details and pricing
5. Select dates and book a car
6. Manage bookings from dashboard

### For Administrators
1. Login with admin credentials
2. View dashboard statistics
3. Add/edit/delete cars
4. Manage booking requests
5. View user accounts

## Security Features

- Password hashing with PHP's password_hash()
- SQL injection prevention with PDO prepared statements
- Session-based authentication
- Input sanitization and validation
- CSRF protection considerations

## Customization

### Adding New Car Types
Edit the car type options in:
- `admin/manage_cars.php` (add form)
- `cars.php` (filter options)

### Custom Styling
Modify `assets/css/style.css` for custom themes and layouts.

### Adding New Features
- Create new classes in the `classes/` directory
- Add new pages following the existing structure
- Update navigation in `includes/header.php`

## Troubleshooting

### Common Issues

1. **Database Connection Error**
   - Check MySQL service is running
   - Verify database credentials in `config/database.php`
   - Ensure database exists and is imported

2. **File Upload Issues**
   - Check directory permissions for `uploads/` and `images/cars/`
   - Verify PHP upload settings in `php.ini`

3. **Session Issues**
   - Ensure `session_start()` is called at the top of pages
   - Check browser cookie settings

4. **URL Issues**
   - Update `BASE_URL` in `config/config.php` if not using XAMPP default setup

## License

This project is for educational purposes. Feel free to modify and use according to your needs.

## Support

For issues and questions, please check:
- Error logs in XAMPP
- Browser developer console
- PHP error reporting (enabled in config)

## Future Enhancements

- Payment gateway integration
- Email notifications
- Advanced reporting
- Mobile app API
- Multi-language support
- Advanced search with geolocation
