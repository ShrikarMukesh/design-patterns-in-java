# Design Patterns Interview Guide

This document provides real-world examples and code implementations for common design patterns, tailored for an interview context with a focus on Healthcare, Banking, and IoT domains.

---

## 1. Creational Patterns

### Singleton Pattern
**Definition:** Ensures that a class has only one instance and provides a global point of access to it.

**Real-World Examples:**
1.  **Healthcare:** **Electronic Health Record (EHR) Logger.** There should only be one centralized logging system writing access logs to a secure audit file to ensure data integrity and prevent race conditions when recording patient data access.
2.  **Banking:** **Central Configuration Manager.** A banking application caches global configurations (like currency exchange rates or interest rate policies) in a single object to ensure all services use consistent data.
3.  **IoT:** **Device Connection Manager.** In an IoT gateway, a single connection manager maintains the state of all connected sensors to prevent duplicate connections or inconsistent device states.

**Code Example (Healthcare Log Manager):**

```java
package com.healthcare.system;

/**
 * Singleton class for managing audit logs in a Healthcare system.
 * This class ensures only one instance handles file writing to avoid conflicts.
 */
public class EHRSystemLogger {

    // 1. Create a private static instance of the class. 
    // volatile ensures that multiple threads handle the singleton instance correctly when it is being initialized to the instance variable.
    private static volatile EHRSystemLogger instance;

    // 2. Make the constructor private to prevent instantiation from other classes.
    private EHRSystemLogger() {
        // Code to initialize the logger, e.g., opening the audit file.
        System.out.println("Logger initialized.");
    }

    // 3. Provide a public static method that returns the instance of the class.
    public static EHRSystemLogger getInstance() {
        // Double-checked locking logic to ensure thread safety and performance.
        
        // Check if the instance is null.
        if (instance == null) {
            // Synchronize on the class level to ensure only one thread can enter this block.
            synchronized (EHRSystemLogger.class) {
                // Check again if the instance is null inside the synchronized block.
                if (instance == null) {
                    // Create the single instance.
                    instance = new EHRSystemLogger();
                }
            }
        }
        // Return the existing or newly created instance.
        return instance;
    }

    // Example business method
    public void logAccess(String userId, String patientId) {
        System.out.println("User " + userId + " accessed record of " + patientId);
    }
}
```

---

### Factory Method Pattern
**Definition:** Defines an interface for creating an object, but let subclasses decide which class to instantiate.

**Real-World Examples:**
1.  **Healthcare:** **Report Generation Factory.** Different departments (Radiology, Pathology, Billing) need different types of reports. A factory can create `RadiologyReport`, `PathologyReport`, etc., based on input.
2.  **Banking:** **Account Creation Factory.** A factory creates different account types (`SavingsAccount`, `CurrentAccount`, `LoanAccount`) based on the customer's choice.
3.  **IoT:** **Sensor Data Parser Factory.** Factories allow the creation of parsers for different protocols (e.g., `MqttParser`, `HttpParser`, `CoapParser`) dynamically based on the incoming message type.

**Code Example (Banking Account Factory):**

```java
package com.banking.system;

// Interface for Bank Account
interface BankAccount {
    void processAccount();
}

// Concrete implementation for Savings Account
class SavingsAccount implements BankAccount {
    @Override
    public void processAccount() {
        // Logic specific to savings account
        System.out.println("Processing Savings Account... Adding interest.");
    }
}

// Concrete implementation for Current Account
class CurrentAccount implements BankAccount {
    @Override
    public void processAccount() {
        // Logic specific to current account
        System.out.println("Processing Current Account... Checking overdraft limit.");
    }
}

// Factory Class
public class AccountFactory {

    // Factory method to create objects based on the type
    public static BankAccount createAccount(String type) {
        // Check the type provided and return the corresponding object
        if (type.equalsIgnoreCase("SAVINGS")) {
            // Return a new instance of SavingsAccount
            return new SavingsAccount(); 
        } else if (type.equalsIgnoreCase("CURRENT")) {
            // Return a new instance of CurrentAccount
            return new CurrentAccount();
        }
        // Throw an exception if the type is unknown
        throw new IllegalArgumentException("Unknown account type: " + type);
    }
}

// Usage
class BankApp {
    public static void main(String[] args) {
        // Create a Savings Account without knowing the specific class logic
        BankAccount account = AccountFactory.createAccount("SAVINGS");
        account.processAccount();
    }
}
```

---

### Abstract Factory Pattern
**Definition:** Provides an interface for creating families of related or dependent objects without specifying their concrete classes.

**Real-World Examples:**
1.  **Healthcare:** **UI Theme Factory.** A hospital app might need a `DoctorTheme` (Dark mode, complex charts) vs `PatientTheme` (Light mode, simple text). The factory creates a family of UI elements (Buttons, TextFields) consistent with the theme.
2.  **Banking:** **Loan Processing Factory.** Creating a family of objects for different regions (e.g., `USA_LoanValidator`, `USA_TaxCalculator`) vs (`EU_LoanValidator`, `EU_TaxCalculator`) ensuring that a US loan isn't processed with EU tax rules.
3.  **IoT:** **Smart Home Drivers.** A factory creates a family of drivers for a specific ecosystem, e.g., `AppleHomeKitFactory` creates `HomeKitLight`, `HomeKitThermostat`, while `GoogleHomeFactory` creates `GoogleNestLight`, `GoogleNestThermostat`.

**Code Example (IoT Ecosystem):**

```java
package com.iot.ecosystem;

// Use Case: Creating devices for different ecosystems (Apple vs Google)

// 1. Abstract Products
interface Light {
    void turnOn();
}

interface Thermostat {
    void setTemperature(int temp);
}

// 2. Concrete Products for Apple HomeKit
class HomeKitLight implements Light {
    public void turnOn() { System.out.println("HomeKit Light turned ON."); }
}

class HomeKitThermostat implements Thermostat {
    public void setTemperature(int temp) { System.out.println("HomeKit Thermostat set to " + temp); }
}

// 3. Concrete Products for Google Home
class GoogleLight implements Light {
    public void turnOn() { System.out.println("Google Light turned ON."); }
}

class GoogleThermostat implements Thermostat {
    public void setTemperature(int temp) { System.out.println("Google Thermostat set to " + temp); }
}

// 4. Abstract Factory Interface
interface SmartHomeFactory {
    // Create a Light object
    Light createLight();
    // Create a Thermostat object
    Thermostat createThermostat();
}

// 5. Concrete Factory for Apple
class AppleFactory implements SmartHomeFactory {
    // Create HomeKit specific light
    public Light createLight() { return new HomeKitLight(); }
    // Create HomeKit specific thermostat
    public Thermostat createThermostat() { return new HomeKitThermostat(); }
}

// 6. Concrete Factory for Google
class GoogleFactory implements SmartHomeFactory {
    // Create Google specific light
    public Light createLight() { return new GoogleLight(); }
    // Create Google specific thermostat
    public Thermostat createThermostat() { return new GoogleThermostat(); }
}
```

---

### Builder Pattern
**Definition:** Separates the construction of a complex object from its representation so that the same construction process can create different representations.

**Real-World Examples:**
1.  **Healthcare:** **Prescription Builder.** A prescription is a complex object containing patient info, multiple medicines (each with dosage, frequency), and doctor notes. A builder allows step-by-step construction.
2.  **Banking:** **Loan Agreement Builder.** Constructing a legal loan document involves many optional clauses (insurance, collateral, guarantor) based on the loan type.
3.  **IoT:** **Device Configuration Payload.** Constructing a complex configuration JSON/Packet to send to a device (setting wifi, sample rate, sleep cycle, server endpoints).

**Code Example (Healthcare Prescription):**

```java
package com.healthcare.workflow;

import java.util.ArrayList;
import java.util.List;

// The complex object
class Prescription {
    private String patientName;
    private String doctorName;
    private List<String> medications;
    private String notes;

    // Private constructor so it can only be created via Builder
    public Prescription(String patientName, String doctorName, List<String> medications, String notes) {
        this.patientName = patientName;
        this.doctorName = doctorName;
        this.medications = medications;
        this.notes = notes;
    }

    @Override
    public String toString() {
        return "Prescription [Patient=" + patientName + ", Meds=" + medications + "]";
    }
}

// The Builder Class
class PrescriptionBuilder {
    private String patientName;
    private String doctorName;
    private List<String> medications = new ArrayList<>();
    private String notes;

    // Step 1: Set mandatory fields
    public PrescriptionBuilder(String patientName) {
        this.patientName = patientName;
    }

    // Step 2: Fluent methods for optional or list fields
    public PrescriptionBuilder assignedDoctor(String doctorName) {
        this.doctorName = doctorName;
        // Return 'this' to allow method chaining
        return this;
    }

    public PrescriptionBuilder addMedication(String med) {
        this.medications.add(med);
        // Return 'this' to allow method chaining
        return this;
    }

    public PrescriptionBuilder addNotes(String notes) {
        this.notes = notes;
        // Return 'this' to allow method chaining
        return this;
    }

    // Step 3: Final build method
    public Prescription build() {
        // Return the fully constructed object
        return new Prescription(patientName, doctorName, medications, notes);
    }
}

// Usage
class HospitalApp {
    public void createRx() {
        // Building object step-by-step
        Prescription rx = new PrescriptionBuilder("John Doe")
            .assignedDoctor("Dr. Smith") // Optional
            .addMedication("Aspirin 100mg") // List item
            .addMedication("Antibiotic") // List item
            .build(); // Finalize construction
            
        System.out.println(rx);
    }
}
```

---

### Prototype Pattern
**Definition:** Specifies the kinds of objects to create using a prototypical instance, and create new objects by copying this prototype.

**Real-World Examples:**
1.  **Healthcare:** **Lab Test Templates.** When creating a new "Blood Test" order, instead of setting up all 50 parameters from scratch, the system clones a standard "Blood Test Template" object and modifies just the patient ID.
2.  **Banking:** **Account Statement Cloning.** When generating a monthly statement, the system might clone a previous month's statement structure/format object and just populate new transaction data, saving overhead of re-initialization.
3.  **IoT:** **Device Twin.** In the cloud, a "Device Twin" is often a cached prototype of the physical device's configuration. When provisioning 1000 new smart bulbs, you clone the configuration profile of a "Gold Master" bulb.

**Code Example (IoT Device Profile):**

```java
package com.iot.provisioning;

// Interface requiring clone capability
abstract class DeviceProfile implements Cloneable {
    public String firmwareVersion;
    public String networkConfig;

    public DeviceProfile() {
        // Simulating expensive initialization (e.g., parsing config files)
        try { Thread.sleep(1000); } catch (Exception e) {}
    }

    // The method to clone the object
    @Override
    public Object clone() {
        Object clone = null;
        try {
            // Java's native shallow copy
            clone = super.clone();
        } catch (CloneNotSupportedException e) {
            e.printStackTrace();
        }
        return clone;
    }
}

// Concrete Prototype
class CameraProfile extends DeviceProfile {
    public String resolution;

    public CameraProfile() {
        // Setting defaults
        this.firmwareVersion = "1.0.0";
        this.resolution = "1080p";
    }
}

// Usage
class ProvisioningService {
    public static void main(String[] args) {
        // 1. Create an initial "master" object (Expensive)
        CameraProfile masterProfile = new CameraProfile();
        masterProfile.networkConfig = "192.168.1.1";
        
        // 2. Clone it for a new device (Cheap/Fast)
        CameraProfile newDevice = (CameraProfile) masterProfile.clone();
        
        // 3. Customize the clone
        newDevice.networkConfig = "192.168.1.55"; // unique IP
        
        // masterProfile remains unchanged
    }
}
```

---

## 2. Structural Patterns

### Decorator Pattern
**Definition:** Attaches additional responsibilities to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.

**Real-World Examples:**
1.  **Healthcare:** **Insurance Coverage Decorator.** A patient has a base "Billing Object". You can decorate it with "MedicareDecorator" or "privateInsuranceDecorator" which alters the `calculateFinalCost()` method.
2.  **Banking:** **Account Interest & Fees.** A basic "Account" object can be wrapped with "HighInterestDecorator" or "OverdraftFeeDecorator" to dynamically add rules to transactions without modifying the core Account class.
3.  **IoT:** **Data Stream Enrichment.** A raw "SensorData" object can be passed through a "TimestampDecorator", then an "EncryptionDecorator", then a "CompressionDecorator" before transmission.

**Code Example (Banking Service Fee/Bonus):**

```java
package com.banking.decorators;

// 1. Component Interface
interface BankService {
    double getCost();
    String getDescription();
}

// 2. Concrete Component
class BasicAccountService implements BankService {
    @Override
    public double getCost() {
        return 10.0; // Base monthly fee
    }

    @Override
    public String getDescription() {
        return "Basic Account Service";
    }
}

// 3. Base Decorator
abstract class ServiceDecorator implements BankService {
    protected BankService decoratedService;

    public ServiceDecorator(BankService service) {
        this.decoratedService = service;
    }

    public double getCost() {
        return decoratedService.getCost();
    }

    public String getDescription() {
        return decoratedService.getDescription();
    }
}

// 4. Concrete Decorators
class SMSAlertDecorator extends ServiceDecorator {
    public SMSAlertDecorator(BankService service) {
        super(service);
    }

    @Override
    public double getCost() {
        return super.getCost() + 2.0; // Add cost for SMS alerts
    }

    @Override
    public String getDescription() {
        return super.getDescription() + ", SMS Alerts";
    }
}

class InsuranceDecorator extends ServiceDecorator {
    public InsuranceDecorator(BankService service) {
        super(service);
    }

    @Override
    public double getCost() {
        return super.getCost() + 5.0; // Add cost for insurance
    }

    @Override
    public String getDescription() {
        return super.getDescription() + ", Accident Insurance";
    }
}

// Usage
class BankingApp {
    public static void main(String[] args) {
        // Start with a basic account
        BankService myService = new BasicAccountService();
        System.out.println(myService.getDescription() + " $" + myService.getCost());

        // Add SMS alerts
        myService = new SMSAlertDecorator(myService);
        System.out.println(myService.getDescription() + " $" + myService.getCost());

        // Add Insurance
        myService = new InsuranceDecorator(myService);
        System.out.println(myService.getDescription() + " $" + myService.getCost());
    }
}
```

---

### Facade Pattern
**Definition:** Provides a simplified interface to a complex subsystem.

**Real-World Examples:**
1.  **Healthcare:** **Hospital Admission Facade.** Admitting a patient involves checking insurance transparency, assigning a bed, notifying a doctor, and creating a food plan. A `HospitalAdmission` facade provides a single method `admitPatient()` that coordinates all these subsystems.
2.  **Banking:** **Loan Application Facade.** Applying for a loan needs credit score checking, background verification, and existing debt calculation. A Facade bundles these calls into `applyForLoan()`.
3.  **IoT:** **Smart Home Mode.** A "Good Night" mode involves locking doors, turning off lights, setting the thermostat, and arming the security system. A `SmartHomeFacade` exposes a simple `activateNightMode()` method.

**Code Example (IoT Smart Home Hub):**

```java
package com.iot.facade;

// Complex Subsystems
class Lights {
    public void dim(int level) { System.out.println("Lights dimmed to " + level + "%"); }
}

class Thermostat {
    public void setMode(String mode) { System.out.println("Thermostat set to " + mode); }
}

class SecuritySystem {
    public void arm() { System.out.println("Security System ARMED"); }
}

class EntertainmentSystem {
    public void playMovieMode() { System.out.println("TV on, Soundbar set to Cinema"); }
}

// Facade
class SmartHomeFacade {
    private Lights lights;
    private Thermostat thermostat;
    private SecuritySystem security;
    private EntertainmentSystem media;

    public SmartHomeFacade() {
        this.lights = new Lights();
        this.thermostat = new Thermostat();
        this.security = new SecuritySystem();
        this.media = new EntertainmentSystem();
    }

    // Simplified Interface 1
    public void watchMovie() {
        System.out.println("--- Setting up Movie Mode ---");
        lights.dim(20);
        thermostat.setMode("Comfort");
        media.playMovieMode();
    }

    // Simplified Interface 2
    public void leaveHome() {
        System.out.println("--- Leaving Home ---");
        lights.dim(0);
        thermostat.setMode("Eco");
        security.arm();
    }
}

// Usage
class HomeApp {
    public static void main(String[] args) {
        SmartHomeFacade home = new SmartHomeFacade();
        
        // User only interacts with the simple facade methods
        home.watchMovie();
        home.leaveHome();
    }
}
```

---

## 3. Behavioral Patterns

### Observer Pattern
**Definition:** Defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

**Real-World Examples:**
1.  **Healthcare:** **Patient Vitals Monitor.** When a heart rate monitor detects a spike, it notifies multiple observers: the Nurse Station Dashboard, the Doctor's Pager, and the central Histoy Log.
2.  **Banking:** **Stock Market Ticker.** When a stock price changes (Subject), it automatically notifies all subscribed traders (Observers) and the analytics engine.
3.  **IoT:** **Fire Alarm System.** When a smoke sensor (Subject) detects smoke, it notifies the Siren, the Sprinkler System, and the User's Mobile App (Observers).

**Code Example (Banking Stock Market):**

```java
package com.banking.trading;

import java.util.ArrayList;
import java.util.List;

// 1. Observer Interface
interface Investor {
    void update(String stockSymbol, double price);
}

// 2. Subject Interface
interface StockMarket {
    void registerObserver(Investor investor);
    void removeObserver(Investor investor);
    void notifyObservers();
}

// 3. Concrete Subject
class StockExchange implements StockMarket {
    private List<Investor> investors = new ArrayList<>();
    private String stockSymbol;
    private double price;

    public void setStockPrice(String symbol, double price) {
        this.stockSymbol = symbol;
        this.price = price;
        notifyObservers(); // Automatically notify on change
    }

    @Override
    public void registerObserver(Investor investor) {
        investors.add(investor);
    }

    @Override
    public void removeObserver(Investor investor) {
        investors.remove(investor);
    }

    @Override
    public void notifyObservers() {
        for (Investor investor : investors) {
            investor.update(stockSymbol, price);
        }
    }
}

// 4. Concrete Observers
class MobileAppInvestor implements Investor {
    private String name;
    public MobileAppInvestor(String name) { this.name = name; }

    @Override
    public void update(String stockSymbol, double price) {
        System.out.println("Mobile Notification to " + name + ": " + stockSymbol + " is now $" + price);
    }
}

class AutoTradingBot implements Investor {
    @Override
    public void update(String stockSymbol, double price) {
        if (price < 100) {
            System.out.println("Trading Bot: Buying " + stockSymbol + " at $" + price);
        }
    }
}

// Usage
class TradingSystem {
    public static void main(String[] args) {
        StockExchange nyse = new StockExchange();
        
        Investor alice = new MobileAppInvestor("Alice");
        Investor bot = new AutoTradingBot();

        nyse.registerObserver(alice);
        nyse.registerObserver(bot);

        // Price changes trigger notifications
        nyse.setStockPrice("GOOG", 150.0);
        nyse.setStockPrice("GOOG", 95.0); // Bot should buy
    }
}
```

---

### Strategy Pattern
**Definition:** Defines a family of algorithms, encapsulates each one, and makes them interchangeable. Strategy lets the algorithm vary independently from clients that use it.

**Real-World Examples:**
1.  **Healthcare:** **Treatment Cost Calculation.** A hospital system calculates patient bills differently based on their payer. Strategies: `SelfPayStrategy`, `MedicareStrategy`, `PrivateInsuranceStrategy`. All implement `calculate(bill)`.
2.  **Banking:** **Payment Processing.** When paying for an item, a user can choose `CreditCardPayment`, `PayPalPayment`, or `CryptoPayment`. The core checkout logic remains the same; only the payment execution strategy changes.
3.  **IoT:** **Data Transmission Strategy.** An IoT device monitors battery life. If battery > 50%, use `WiFiHighQualityStrategy`. If battery < 20%, switch to `LoRaLowPowerStrategy`.

**Code Example (Banking Payment System):**

```java
package com.banking.payments;

// 1. Strategy Interface
interface PaymentStrategy {
    void pay(double amount);
}

// 2. Concrete Strategies
class CreditCardPayment implements PaymentStrategy {
    private String name;
    public CreditCardPayment(String name) { this.name = name; }

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using Credit Card (" + name + ")");
    }
}

class CryptoPayment implements PaymentStrategy {
    private String walletId;
    public CryptoPayment(String walletId) { this.walletId = walletId; }

    @Override
    public void pay(double amount) {
        System.out.println("Paid $" + amount + " using Crypto Wallet (" + walletId + ")");
    }
}

// 3. Context
class ShoppingCart {
    // The context maintains a reference to a Strategy object
    private PaymentStrategy paymentStrategy;

    public void setPaymentStrategy(PaymentStrategy strategy) {
        this.paymentStrategy = strategy;
    }

    public void checkout(double amount) {
        if (paymentStrategy == null) {
            System.out.println("Please select a payment method.");
        } else {
            paymentStrategy.pay(amount);
        }
    }
}

// Usage
class ECommerceApp {
    public static void main(String[] args) {
        ShoppingCart cart = new ShoppingCart();
        
        // User selects Credit Card
        cart.setPaymentStrategy(new CreditCardPayment("John Doe"));
        cart.checkout(100.0);

        // User switches to Crypto
        cart.setPaymentStrategy(new CryptoPayment("0x123abc..."));
        cart.checkout(50.0);
    }
}
```
