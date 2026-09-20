# Database Schema

Database: **`adexcel`** (SQL Server). Five tables.

## Login
Accounts for all three roles.

| Column | Type | Notes |
| --- | --- | --- |
| id | varchar(50) | user id |
| name | varchar(50) | |
| Email | varchar(50) | login identifier |
| Password | varchar(255) | **PBKDF2 hash** (widened from 50 to fit hashes) |
| address | varchar(500) | |
| city | varchar(50) | |
| state | varchar(50) | |
| landmark | varchar(50) | |
| mobile | varchar(50) | |
| type | varchar(50) | `user` / `howner` / `admin` |
| status | varchar(50) | `yes` (verified) / `no` (pending) |

## Location
Owner-defined locations.

| Column | Type |
| --- | --- |
| Id | int |
| name | varchar(50) |
| pincode | varchar(50) |

## Hoarding
Advertising spaces listed by owners.

| Column | Type |
| --- | --- |
| hid | int |
| size | varchar(50) |
| location | varchar(50) |
| cost | decimal |
| description | varchar(1500) |
| emailid | varchar(50) (owner) |

## Booking
Advertiser bookings of hoardings.

| Column | Type |
| --- | --- |
| bookid | int |
| hid | int (hoarding) |
| fromdate | varchar(50) |
| todate | varchar(50) |
| totalcost | varchar(50) |
| emailid | varchar(50) (advertiser) |
| status | varchar(50) |

## Payment
Payments against bookings.

| Column | Type |
| --- | --- |
| payid | int |
| bookid | varchar(50) |
| totalcost | varchar(50) |
| pdate | varchar(50) |
| mode | varchar(50) |
| no | varchar(50) |
| month | varchar(50) |
| year | varchar(50) |
| emailid | varchar(50) |

> New ids are generated with `MAX(id)+1` (collision-safe). Widen `Login.Password`
> to `varchar(255)` before importing so password hashes are not truncated.
