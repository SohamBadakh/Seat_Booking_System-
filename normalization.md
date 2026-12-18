# Normalization 

## 1NF 
Every column holds one value. The seats of a booking are rows in 'booked_seats' , not a list inside 'bookings'. 

## 2NF
Tables with a single-column key cannot have partial dependencies. In 'booked_seats' the key is(show_id, seat_id) and 'price' describe that exact seat in that exact show.

## 3NF
No column depends on another non-key column.
- 'movie_id' is not stored in 'bookings' or ' booked_seats', because 'show_id' already tells us the movie 
- 'screen_id' is not stored in 'booked_seats' , because 'show_id'already tells us the screen . 

## Deliberate repetition 
'show_id' appears int both 'bookings' and 'booked_sets' so that UNIQUE (show_id,seat_id) can stop double booking inside one table. The foreign key (booking_id, show_id) keeps both copies consistent. 

## stored on purpose 
'bookings.total_amount' equals the sum of 'booked_seats.price'. It is stored for fast reads and must be kept in sync by the booking function.

## Rules enforced by the booking function , not by the schema
1.A booking has at most 6 seats.
2.A seat must belong to the same screen as the show. 