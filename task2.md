# Please write your answers for Task 2 here ..
 **Activity 1: List all crew members (names and ranks)**

 SELECT name, rank
FROM crew;

 **Activity 2: List all ships and their types**

 SELECT ship_name, ship_type
FROM ships;

 **Activity 3: List all treasure maps and their locations**

 SELECT map_name, treasure_location
FROM maps;

**Activity 4: Pair each crew member with the ship they belong to**

SELECT c.name AS crew_member, c.rank, s.ship_name
FROM crew c
JOIN ships s ON c.ship_id = s.ship_id;

**Activity 5: Trace the route of each ship (start, end, distance)**

SELECT s.ship_name, r.start_location, r.end_location, r.distance_km
FROM routes r
JOIN ships s ON r.ship_id = s.ship_id;

 longest journey:

 SELECT s.ship_name, r.start_location, r.end_location, r.distance_km
FROM routes r
JOIN ships s ON r.ship_id = s.ship_id
ORDER BY r.distance_km DESC
LIMIT 1;

**Activity 6: Group pirates by rank and count**

SELECT rank, COUNT(*) AS number_of_pirates
FROM crew
GROUP BY rank;

**Activity 7: Treasure map associated with "The Black Pearl"**

SELECT m.map_name, m.treasure_location
FROM maps m
JOIN routes r ON m.treasure_location = r.end_location
JOIN ships s ON r.ship_id = s.ship_id
WHERE s.ship_name = 'The Black Pearl';

**Activity 8: Which ship has the most crew members**

SELECT s.ship_name, COUNT(c.crew_id) AS crew_count
FROM crew c
JOIN ships s ON c.ship_id = s.ship_id
GROUP BY s.ship_name
ORDER BY crew_count DESC
LIMIT 1;




