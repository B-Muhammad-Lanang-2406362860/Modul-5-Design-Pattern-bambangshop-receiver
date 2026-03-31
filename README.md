# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [✅] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [✅] Commit: `Create Notification model struct.`
    -   [✅] Commit: `Create SubscriberRequest model struct.`
    -   [✅] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [✅] Commit: `Implement add function in Notification repository.`
    -   [✅] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [✅] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [✅] Commit: `Create Notification service struct skeleton.`
    -   [✅] Commit: `Implement subscribe function in Notification service.`
    -   [✅] Commit: `Implement subscribe function in Notification controller.`
    -   [✅] Commit: `Implement unsubscribe function in Notification service.`
    -   [✅] Commit: `Implement unsubscribe function in Notification controller.`
    -   [✅] Commit: `Implement receive_notification function in Notification service.`
    -   [✅] Commit: `Implement receive function in Notification controller.`
    -   [✅] Commit: `Implement list_messages function in Notification service.`
    -   [✅] Commit: `Implement list function in Notification controller.`
    -   [✅] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1
**1. In this tutorial, we used RwLock<> to synchronise the use of Vec of Notifications. Explain why it is necessary for this case, and explain why we do not use Mutex<> instead?**
Answer: In a multi-threaded web framework like Rocket, multiple incoming requests might try to access the Vec of notifications at the exact same time. We use RwLock<> because it allows multiple threads to read the data simultaneously, which is highly efficient for endpoints that simply fetch and display the list. A Mutex<>, on the other hand, strictly allows only one thread to access the data at a time, meaning even simple read requests would be forced to wait in line. RwLock<> only locks exclusively when a new notification is actively being written, making it significantly faster for applications where reading happens far more often than writing.

**2. In this tutorial, we used lazy_static external library to define Vec and DashMap as a “static”variable. Compared to Java where we can mutate the content of a static variable via a static function, why did not Rust allow us to do so?**
Answer: Rust's compiler is heavily designed around preventing data races and guaranteeing memory safety across multiple threads. In Java, multiple threads modifying a global static variable can easily corrupt data or cause unpredictable behavior at runtime if not manually synchronized. To completely eliminate this risk, Rust explicitly forbids safe code from directly mutating standard global static variables, and it requires them to be fully initialized with known values at compile-time. The lazy_static crate provides a safe workaround by delaying the initialization of complex, heap-allocated objects like DashMap or Vec until runtime, while forcing you to use thread-safe wrappers to interact with them.

#### Reflection Subscriber-2
**1. Have you explored things outside of the steps in the tutorial, for example: src/lib.rs? If not, explain why you did not do so. If yes, explain things that you have learned from those other parts of code.**
Answer: Yes, I explored src/lib.rs and learned exactly how Rust handles global application state and environment configurations. I discovered how the lazy_static! macro is used to safely instantiate a global reqwest::Client and AppConfig exactly once at runtime. Furthermore, I saw how the dotenvy crate and Rocket's Figment dynamically load environment variables to configure the server's root URLs. I also learned about custom type aliasing and standardizing error responses using Rocket's Custom HTTP status wrappers. This exploration gave me a much deeper understanding of how the core library crate fundamentally supports the web controllers.

**2. Since you have completed the tutorial by now and have tried to test your notification system by spawning multiple instances of Receiver, explain how Observer pattern eases you to plug in more subscribers. How about spawning more than one instance of Main app, will it still be easy enough to add to the system?**
Answer: The Observer pattern makes plugging in new subscribers incredibly easy because the Main app publisher is completely decoupled from the Receiver apps. To add a new subscriber, we simply spin up a new Receiver instance on a different port and send a single subscription request. The publisher just loops through its dynamic list of subscribers and pushes notifications without needing to know anything about the receivers' internal logic. However, spawning multiple instances of the Main app would currently break the system because our DashMap database is stored purely in-memory. To support multiple Main apps, we would need to replace the in-memory map with a centralized external database (like PostgreSQL or Redis) so all instances share the same state.

**3. Have you tried to make your own Tests, or enhance documentation on your Postman collection? If you have tried those features, tell us whether it is useful for your work (it can be your tutorial work or your Group Project).**
Answer: I have not yet tried to make my own tests or enhance the documentation on my Postman collection due to a strict shortage of time. 