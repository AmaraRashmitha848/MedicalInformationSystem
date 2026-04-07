# MedicalInformationSystem
   A C++ Medical Information System for managing patient records securely with object‑oriented design. Includes authentication with password hashing and simulated database storage. Expandable architecture supports patient data management, payments, and future DBMS integration.Designed for scalability and easy integration with external systems. 
#include <iostream>
#include <string>
#include <vector>
#include <fstream>

// Simple hash function (djb2 algorithm) – not cryptographically secure,
// but works for demonstration without external libraries.
std::string simpleHash(const std::string& str) {
    unsigned long hash = 5381;
    for (char c : str) {
        hash = ((hash << 5) + hash) + c; // hash * 33 + c
    }
    return std::to_string(hash);
}

// Patient class
class Patient {
private:
    std::string id;
    std::string name;
    int age;
    std::string medicalHistory;

public:
    Patient(std::string pid, std::string pname, int page, std::string history)
        : id(pid), name(pname), age(page), medicalHistory(history) {}

    void displayInfo() {
        std::cout << "Patient ID: " << id << "\nName: " << name
                  << "\nAge: " << age << "\nHistory: " << medicalHistory << "\n";
    }

    std::string serialize() {
        return id + "," + name + "," + std::to_string(age) + "," + medicalHistory;
    }
};

// Payment class
class Payment {
private:
    std::string patientId;
    double amount;
    bool status;

public:
    Payment(std::string pid, double amt) : patientId(pid), amount(amt), status(false) {}

    void processPayment() {
        status = true;
        std::cout << "Payment of $" << amount << " for Patient " << patientId << " processed successfully.\n";
    }
};

// Authentication system
class AuthSystem {
private:
    std::string storedHash;

public:
    void registerUser(const std::string& password) {
        storedHash = simpleHash(password);
        std::cout << "User registered securely.\n";
    }

    bool login(const std::string& password) {
        return simpleHash(password) == storedHash;
    }
};

// Database simulation
class Database {
private:
    std::string filename;

public:
    Database(std::string fname) : filename(fname) {}

    void savePatient(Patient& p) {
        std::ofstream file(filename, std::ios::app);
        file << p.serialize() << "\n";
        file.close();
    }

    void loadPatients() {
        std::ifstream file(filename);
        std::string line;
        std::cout << "\n--- Patient Records ---\n";
        while (getline(file, line)) {
            std::cout << line << "\n";
        }
        file.close();
    }
};

// Main system
int main() {
    AuthSystem auth;
    auth.registerUser("securePassword123");

    std::string inputPassword;
    std::cout << "Enter password to login: ";
    std::cin >> inputPassword;

    if (!auth.login(inputPassword)) {
        std::cout << "Authentication failed!\n";
        return 0;
    }

    std::cout << "Login successful!\n";

    Database db("patients.txt");

    Patient p1("P001", "Alice", 30, "Diabetes");
    Patient p2("P002", "Bob", 45, "Hypertension");

    db.savePatient(p1);
    db.savePatient(p2);

    p1.displayInfo();
    p2.displayInfo();

    Payment pay("P001", 200.50);
    pay.processPayment();

    db.loadPatients();

    return 0;
}
