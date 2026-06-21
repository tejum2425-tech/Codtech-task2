# Codtech-task2
-- Create and initialize the database
CREATE DATABASE HotelBankingDB;
USE HotelBankingDB;

-- 1. Guests Table
CREATE TABLE Guests (
    GuestID INT PRIMARY KEY AUTO_INCREMENT,
    FullName VARCHAR(100) NOT NULL,
    Email VARCHAR(100) UNIQUE NOT NULL,
    Phone VARCHAR(20)
);

-- 2. Rooms Table
CREATE TABLE Rooms (
    RoomID INT PRIMARY KEY,
    RoomType VARCHAR(50) NOT NULL,
    PricePerNight DECIMAL(10, 2) NOT NULL,
    Status VARCHAR(20) DEFAULT 'Available'
);

-- 3. Bookings Table
CREATE TABLE Bookings (
    BookingID INT PRIMARY KEY AUTO_INCREMENT,
    GuestID INT,
    RoomID INT,
    CheckInDate DATE NOT NULL,
    CheckOutDate DATE NOT NULL,
    TotalAmount DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (GuestID) REFERENCES Guests(GuestID) ON DELETE CASCADE,
    FOREIGN KEY (RoomID) REFERENCES Rooms(RoomID) ON DELETE CASCADE
);

-- 4. Transactions Table (The Financial/Banking Ledger)
CREATE TABLE Transactions (
    TransactionID INT PRIMARY KEY AUTO_INCREMENT,
    BookingID INT,
    PaymentDate TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    AmountPaid DECIMAL(10, 2) NOT NULL,
    PaymentMethod VARCHAR(50) NOT NULL, -- e.g., 'Credit Card', 'UPI', 'Bank Transfer'
    PaymentStatus VARCHAR(20) DEFAULT 'Completed',
    FOREIGN KEY (BookingID) REFERENCES Bookings(BookingID) ON DELETE CASCADE
);
SELECT 
    B.BookingID, 
    G.FullName AS GuestName, 
    B.RoomID, 
    B.TotalAmount, 
    T.PaymentMethod, 
    T.PaymentStatus 
FROM Bookings B
INNER JOIN Guests G ON B.GuestID = G.GuestID
INNER JOIN Transactions T ON B.BookingID = T.BookingID;

**Expected SQL Output:**

BookingIDGuestNameRoomIDTotalAmountPaymentMethodPaymentStatus1Alice Smith1011000.00Bank TransferCompleted2Bob Jones102240.00
Expected SQL Output:

BookingIDGuestNameRoomIDTotalAmountPaymentMethodPaymentStatus1Alice Smith1011000.00Bank TransferCompleted2Bob Jones102240.00
