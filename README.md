# Explainable Dynamic Ride-Sharing Optimiser with Online Service Guarantees

## 1. Team Members

**Team Number:**

| Name | University ID |
|---|---|
| Mohammad Lathif Ahammad | 2300030433 |
| Leela Sai | 2300031180 |
| A D V Naga Sai | 2300030011 |
| B Nikhil | 2300032672 |

## 2. Introduction

RideXAI (Explainable Dynamic Ride-Sharing Optimiser) is a web-based application designed to improve the efficiency of dynamic ride-sharing by matching passenger requests with suitable available vehicles. The system considers important factors such as vehicle seating capacity, pickup distance, and maximum passenger waiting time before assigning a vehicle.

It uses a greedy matching algorithm to select the nearest feasible vehicle and a rule-based explainability mechanism to provide understandable reasons for vehicle selection and rejection. The application aims to make ride-sharing allocation more efficient, transparent, and user-friendly.

## 3. Objectives

- To develop a web-based dynamic ride-sharing application.
- To match passenger requests with suitable available vehicles.
- To validate vehicle seating capacity before assignment.
- To calculate pickup distance using the Euclidean distance formula.
- To ensure that estimated pickup time satisfies the passenger's maximum waiting-time limit.
- To select the nearest feasible vehicle using a greedy algorithm.
- To provide understandable explanations for vehicle selection and rejection.
- To support user registration, login, and ride booking.

## 4. Datasets

The project uses two primary CSV datasets:

**1. Passenger Request Dataset (`requests.csv`)**

Contains information about incoming passenger ride requests.

| Field | Description |
|---|---|
| request_id | Unique passenger request identifier |
| request_time | Time when the request is created |
| pickup_x, pickup_y | Passenger pickup coordinates |
| dropoff_x, dropoff_y | Passenger destination coordinates |
| passengers | Number of passengers |
| max_wait_min | Maximum acceptable waiting time |

**2. Vehicle Dataset (`vehicles.csv`)**

Contains information about available fleet vehicles.

| Field | Description |
|---|---|
| vehicle_id | Unique vehicle identifier |
| current_x, current_y | Current vehicle coordinates |
| capacity | Total seating capacity |
| occupied_seats | Number of occupied seats |

The project evaluation uses a sample dataset containing 10 passenger requests and 6 fleet vehicles.

## 5. Architecture Explanation

RideXAI follows a layered web application architecture consisting of three major layers:
<p align="center">
  <img src="architectureDigm.png" alt="RideXAI System Architecture" width="650">
</p>

- **Frontend Layer:** Developed using HTML, CSS, and JavaScript. It provides the user interface for registration, login, viewing ride requests, displaying matching results, and booking vehicles.
- **Backend Layer:** Developed using Python and Flask. It handles API requests, user authentication, request validation, vehicle matching, and booking operations.
- **Data Layer:** Uses CSV files to store passenger requests and vehicle information, while MySQL stores user details and confirmed booking records.

The backend processes passenger requests, evaluates vehicle constraints, calculates pickup distances, selects the nearest feasible vehicle, and generates explanations that are displayed on the frontend.

## 6. Project Architecture

```mermaid
flowchart TD
    A["Passenger / User"] --> B["Frontend Interface"]
    B --> C["Flask Backend API"]

    C --> D["User Authentication"]
    C --> E["Ride Request Processing"]

    E --> F["Passenger Request Dataset"]
    E --> G["Vehicle Dataset"]

    F --> H["Vehicle Matching Module"]
    G --> H

    H --> I["Capacity Validation"]
    I --> J["Waiting-Time Validation"]
    J --> K["Euclidean Distance Calculation"]
    K --> L["Greedy Vehicle Selection"]

    L --> M["Explainability Module"]
    M --> N["Matching Results"]

    C --> O["Booking Module"]
    O --> P[("MySQL Database")]

    N --> B
    P --> B
```

**Architecture Workflow:**

1. The passenger accesses the web application.
2. The frontend sends the ride request to the Flask backend.
3. The backend retrieves passenger and vehicle information from the datasets.
4. The matching module checks seating capacity and waiting-time constraints.
5. The distance module calculates pickup distances.
6. The greedy algorithm selects the nearest feasible vehicle.
7. The explainability module generates reasons for the matching decision.
8. The results are displayed to the passenger.
9. The passenger can book a feasible vehicle, and the booking details are stored in MySQL.

## 7. Conclusion

RideXAI provides a transparent and efficient approach to dynamic ride-sharing through constraint-based vehicle matching and explainable decision-making. By considering seating capacity, pickup distance, and passenger waiting-time limits, the system identifies suitable vehicles for incoming ride requests.

The integration of a web interface, Flask backend, matching algorithm, and database provides a foundation for a practical ride-sharing application. Future enhancements can include real-time GPS tracking, road-network-based route optimisation, traffic-aware travel-time estimation, and advanced vehicle allocation techniques.
