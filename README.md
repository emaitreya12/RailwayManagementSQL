# RailwayManagementSQL
I built a transactional SQL-based Railway Management System in MySQL with a normalized schema. Booking uses a stored procedure that checks seat availability, books seats atomically, and rolls back on conflicts. Cancellation marks bookings CANCELLED, and reporting queries show revenue and occupancy.
