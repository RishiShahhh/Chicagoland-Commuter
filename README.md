# Chicagoland Commuter

A multimodal trip planning application that helps users find efficient travel routes throughout the Chicago metropolitan area by comparing public transportation, driving, biking, and park and ride options.

## Project Overview

Chicagoland Commuter is a web application designed to simplify commuting throughout Chicago and its surrounding suburbs.

The objective of this project is to provide users with a single platform that compares multiple transportation options while considering travel times, transfers, traffic conditions, and real time transit delays.

For example, a commuter traveling from Elgin to the University of Illinois Chicago can compare driving directly to campus with driving to a Metra station, taking a train downtown, and transferring to a CTA bus.

The application can also be installed on the home screen of iPhone and Android devices.

## Project Screenshots

### Park and Ride

![Park and Ride](screenshots/park-and-ride.png)

A commute to UIC using driving, Metra, and CTA bus services,
including estimated travel times and transfer information.

### Public Transportation Planning

![Transit Planning](screenshots/transit-planning.png)

A trip from Naperville to Soldier Field using Metra and CTA
buses, including departure times, stops, and walking connections.


## Project Demonstration

The following video demonstrates the current functionality of Chicagoland Commuter, which is still a work in progress.

[Watch Project Demonstration](https://drive.google.com/file/d/1KaXmeOTFhQpL7q_xMRwm2jqcJsvPYxN2/view?usp=sharing)

## Key Features

- **Multimodal Trip Planning:** Compare transportation options across CTA, Metra, and Pace.
- **Location Search:** Search using street addresses, station names, or the user's current location.
- **Park and Ride:** Identify nearby Metra stations with parking and compare commute options.
- **Driving Comparison:** Calculate driving routes using typical traffic conditions.
- **Bike Routing:** Generate bicycle routes while prioritizing bike-friendly roads.
- **Divvy Integration:** Combine bike-sharing services with public transportation using live bike and dock availability.
- **Real-Time Transit Updates:** Display live arrival times and adjust routes based on transit delays when live data is available.
- **Saved Trips:** Allow users to save frequently used routes without creating an account.
- **Leave-By Notifications:** Notify users when it is time to leave based on current travel conditions.
- **Delay Prediction:** Use an optional machine learning model to identify patterns in train delays.

## Development Process

The project combines software engineering, transportation data, routing algorithms, database management, and machine learning.

The development process includes:

1. Collecting and processing transportation schedules from CTA, Metra, and Pace.
2. Developing a custom RAPTOR algorithm for public transportation routing.
3. Integrating street routing for driving and biking.
4. Designing a database to manage transportation schedules and geographic information.
5. Developing a user interface for searching and comparing travel options.
6. Integrating real time transportation APIs.
7. Implementing saved trips and push notifications.
8. Developing an optional machine learning model for train delay prediction.
9. Testing routing algorithms, data processing, and application functionality.
10. Preparing cloud deployment and automated development workflows.

## Technologies Used

| Technology | Purpose |
|---|---|
| Java 25 | Application logic and routing algorithms |
| Python | Machine learning and data processing |
| Spring Boot | Backend application development |
| Vaadin | Web application interface |
| PostgreSQL | Database management |
| PostGIS | Geographic data processing |
| RAPTOR | Public transportation routing |
| GraphHopper | Driving and bicycle routing |
| OpenStreetMap | Street and geographic data |
| PyTorch | Train delay prediction |
| Docker | Containerization |
| Jenkins | Automated testing and deployment |
| Caddy | HTTPS and web server configuration |
| Oracle Cloud | Cloud deployment infrastructure |
| Git and GitHub | Version control |

## Technical Challenges and Solutions

### Multimodal Route Planning

One of the main challenges is combining transportation schedules from multiple agencies into a single trip planner. A custom implementation of the RAPTOR algorithm processes schedules, transfers, and walking connections to identify efficient routes.

### Large Transportation Datasets

Processing millions of transportation schedule records can affect application performance. PostgreSQL bulk imports and in-memory timetable processing help reduce loading and route calculation times.

### Real-Time Transit Delays

Unexpected delays can cause users to miss transportation connections. Real time CTA and Metra data allows the application to update arrival times and recalculate affected portions of a trip.

### Geographic Route Calculations

Comparing driving, biking, and public transportation requires different routing methods. GraphHopper and OpenStreetMap provide street routing, while PostGIS supports geographic data processing.

### Train Delay Prediction

Real time arrival estimates may not always be accurate. The PyTorch model uses collected train observations to identify delay patterns and provide additional information to commuters.
## Results and Future Improvements

Chicagoland Commuter brings multiple transportation options into a single application, allowing users to compare routes and make more informed commuting decisions
