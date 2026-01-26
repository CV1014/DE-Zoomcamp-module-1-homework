# DE-Zoomcamp-module-1-homework

--Q1--
25.3

--Q3--

select count(*) as total_short_trips  from green_taxi_trips
where lpep_dropoff_datetime >= '2025-11-01' AND 
lpep_dropoff_datetime <= '2025-12-01' AND
trip_distance <= 1;

8007

--Q4--
Select lpep_pickup_datetime, max(trip_distance) as max_trip_distance from green_taxi_trips
Where trip_distance < 100
Group by lpep_pickup_datetime
Order by max_trip_distance desc
Limit 1;

88.03

--Q5--

select z."Zone", sum(total_amount) as sum_of_total_amount from green_taxi_trips t
join taxi_zones z on t."PULocationID" = z."LocationID"
where DATE(t.lpep_pickup_datetime) = '2025-11-18'
group by z."Zone"
order by sum_of_total_amount desc

East Harlem North

--Q6--

select b."Zone", t."DOLocationID", max(t."tip_amount") as tip from green_taxi_trips t
join taxi_zones a on t."PULocationID" = a."LocationID"
join taxi_zones b on t."DOLocationID" = b."LocationID"
where a."Zone" = 'East Harlem North'
group by t."DOLocationID", b."Zone"
order by tip desc
limit 1

Yorkville West
