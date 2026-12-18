#Requirements
## Business rules 
1. A seat can be booked only once per show 
2. One booking can have at most 6 seats
3. Booking status is PENDING , CONFIRMED or  CANCELLED

## A customer can 
Browse shows , see seats , book , cancle , view history.


## Scope
- About 1,000 users, 20 movies, 5 screens with 50 seats each
- About 2,000 shows and 20,000 bookings (the document says 500 shows, but that leaves too few seats, as I mentioned before)
- Stack: PostgreSQL, Java 17, JDBC, Maven, Git

