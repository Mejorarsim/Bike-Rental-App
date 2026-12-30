# Bike Rental App

A desktop bike rental management system written in Python with Tkinter and SQLite. It has a map based interface and three roles: users who rent bikes, operators who look after them, and a manager who runs the fleet. It covers four cities: Glasgow, Edinburgh, Aberdeen and Dundee.

This was built as a team project (Team M 15). A recorded walkthrough is in [`Project Walkthrough.mp4`](./Project%20Walkthrough.mp4).

## Features

- Map based interface for renting and managing bikes
- Three roles with separate screens: user, operator and manager
- Login and registration with salted password hashes
- Wallet for users, with top up
- Reports for broken bikes, payment problems and other issues
- Manager dashboard for bikes, users, operators and charts

## Requirements

- Python 3
- Pillow and Matplotlib (Tkinter and SQLite ship with Python)

```bash
pip install pillow matplotlib
```

## How to run

```bash
git clone https://github.com/Mejorarsim/Bike-Rental-App.git
cd Bike-Rental-App
python log.py
```

`log.py` opens the login window. The SQLite database is included at `db/database.db`.

## Demo accounts

These accounts exist in the bundled demo database. Every password is `123456`.

| Role | City | Username |
| --- | --- | --- |
| Manager | All | `admin@qq.com` |
| Operator | Glasgow | `Glasgow@qq.com` |
| Operator | Edinburgh | `Edinburgh@qq.com` |
| Operator | Aberdeen | `Aberdeen@qq.com` |
| Operator | Dundee | `Dundee@qq.com` |
| User | Glasgow | `123@qq.com` |
| User | Edinburgh | `Cb@qq.com` |
| User | Aberdeen | `V@qq.com` |
| User | Dundee | `D@qq.com` |

## Usage guide

### User page

- **Rent a bike:** click a point on the map.
- **Return a bike:** click the green point and enter the final X and Y positions.
- **Add money:** use the Add button to top up the wallet.
- **Submit reports:** use the Reports button to raise a new report.
- **Order history:** view past orders and raise a report against one if needed.

### Operator page

- **Manage bikes:** move, fix or charge bikes on the map.
- **Handle reports:** view, check and resolve user reports.
- **Detailed view:** open the details of a bike or a report.

### Manager page

- **Fleet management:** add or delete bikes, and move bikes between cities.
- **People:** view and manage users and operators.
- **Charts:** open analytics from the Visualization button.

## Database schema

| Table | Fields |
| --- | --- |
| Bike | ID, type, location (X, Y), status, battery, city |
| User | ID, username, email, phone, wallet balance, salt, password hash, city, user type |
| Order | Order ID, user ID, bike ID, start and end coordinates, cost, date |
| Report | Report ID, user ID, bike ID, issue type (Broken, Payment, Other), status |

## Project structure

```
Bike-Rental-App/
├── db/
│   ├── db_config.py        # Database configuration
│   ├── database.db         # SQLite demo database
│   ├── Bike.py             # Bike queries
│   ├── Order.py            # Order queries
│   ├── Report.py           # Report queries
│   └── User.py             # User queries
├── log.py                  # Login window (entry point)
├── register.py             # User registration
├── userPage.py             # User screens
├── userReportInfo.py       # User report details
├── opertorPage.py          # Operator screens
├── opertorReportInfo.py    # Operator report details
├── managerPage.py          # Manager screens
├── man3.py, bikeAdd.py, bikeInfo.py   # Manager and bike helper screens
└── test/                   # Test scripts and a map prototype
```

## Limitations

This is a coursework project, not production software. SQL statements are built with string formatting, so the code should not be reused as is where input is untrusted.
