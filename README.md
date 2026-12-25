# Parking system · Spring Boot and SQLite

A local parking desk application for cars and scooters. Register a vehicle, look up the parking fee, record payment and inspect the parking list.

## Start locally

Use JDK 23 and run the Maven wrapper from the repository root.

```sh
sh mvnw spring-boot:run
```

On Windows use `mvnw.cmd spring-boot:run`. Open [the parking desk](http://localhost:8080/) and [the vehicle list](http://localhost:8080/parkingLotList). SQLite writes `parking_system.db` in the working directory. Use a writable directory and fictional license plates.

## Check the flow

1. Enter a vehicle type and plate. The form posts to `/park`.
2. Confirm the plate appears in the list and use the desk to request a fee at `/calculate`.
3. Record the payment with `/pay` and check the list again. Try an unknown plate to exercise error handling.

See the [controller](src/main/java/com/example/parking_system/controller/ParkingLotController.java) for request handling and [templates](src/main/resources/templates) for the browser forms.
