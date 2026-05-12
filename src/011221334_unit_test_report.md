# Unit Testing Report: Parking System Management

## 0) Team Members

* **011221334** - Md Musfiqur Rahman
* **011221074** - Abdullah Al Masud
* **011221331** - Sharmin Sultana Liza
* **011221291** - Kaium Al Limon

---

## A) Test Case List

| Test ID | Class.Method Under Test | Why this test? | Verdict | Comments/Observations |
| --- | --- | --- | --- | --- |
| **W01** | `Wallet.Wallet()` | Verify default constructor initializes balance to zero. | **PASS** | Default wallet balance is 0.0. |
| **W02** | `Wallet.Wallet(double)` | Verify positive initial balance is stored. | **PASS** | Constructor stores 55.5 correctly. |
| **W03** | `Wallet.Wallet(double)` | Verify zero initial balance is allowed. | **PASS** | Wallet can be created with 0.0 balance. |
| **W04** | `Wallet.Wallet(double)` | Check that negative initial balance is rejected. | **FAIL** | Current constructor accepts negative balance. |
| **W05** | `Wallet.addFunds` | Check balance increases after adding positive amount. | **PASS** | Balance increases correctly. |
| **W06** | `Wallet.addFunds` | Check decimal amount is added correctly. | **PASS** | Floating point addition works within delta. |
| **W07** | `Wallet.addFunds` | Check very small positive amount is accepted. | **PASS** | 0.01 is added correctly. |
| **W08** | `Wallet.addFunds` | Check zero amount is rejected and balance unchanged. | **PASS** | InvalidAmountException is thrown. |
| **W09** | `Wallet.addFunds` | Check negative amount is rejected and balance unchanged. | **PASS** | InvalidAmountException is thrown. |
| **W10** | `Wallet.deductFunds` | Check valid deduction decreases balance. | **PASS** | Balance decreases correctly. |
| **W11** | `Wallet.deductFunds` | Check decimal deduction works correctly. | **PASS** | Floating point deduction works within delta. |
| **W12** | `Wallet.deductFunds` | Check very small deduction works. | **PASS** | 0.01 is deducted correctly. |
| **W13** | `Wallet.deductFunds` | Check exact balance deduction makes balance zero. | **PASS** | Balance becomes 0.0. |
| **W14** | `Wallet.deductFunds` | Check amount greater than balance is rejected. | **PASS** | InsufficientFundsException is thrown. |
| **W15** | `Wallet.deductFunds` | Check zero deduction is rejected. | **PASS** | InvalidAmountException is thrown. |
| **W16** | `Wallet.deductFunds` | Check negative deduction is rejected. | **PASS** | InvalidAmountException is thrown. |
| **W17** | `Wallet.transferFunds` | Check valid transfer moves money to receiver. | **PASS** | Sender and receiver balances update correctly. |
| **W18** | `Wallet.transferFunds` | Check decimal transfer works correctly. | **PASS** | Decimal transfer works within delta. |
| **W19** | `Wallet.transferFunds` | Check very small transfer works. | **PASS** | 0.01 transfer is handled correctly. |
| **W20** | `Wallet.transferFunds` | Check exact balance transfer makes sender zero. | **PASS** | Sender becomes 0.0 and receiver increases. |
| **W21** | `Wallet.transferFunds` | Check insufficient transfer amount is rejected. | **PASS** | Both balances remain unchanged. |
| **W22** | `Wallet.transferFunds` | Check zero transfer amount is rejected. | **PASS** | InvalidAmountException is thrown. |
| **W23** | `Wallet.transferFunds` | Check negative transfer amount is rejected. | **PASS** | InvalidAmountException is thrown. |
| **W24** | `Wallet.transferFunds` | Check null receiver does not deduct sender balance. | **FAIL** | Sender balance is deducted before NullPointerException. |
| **W25** | `Wallet.transferFunds` | Check transferring to same wallet keeps balance unchanged. | **PASS** | Final balance remains unchanged. |
| **W26** | `Wallet.addFunds/deductFunds` | Check multiple valid operations calculate final balance. | **PASS** | Final balance is correct. |
| **W27** | `Wallet.deductFunds` | Check failed operation does not affect later valid operation. | **PASS** | Failed deduction is ignored and final balance is correct. |
| **W28** | `Wallet.Wallet(double)` | Check NaN initial balance is rejected. | **FAIL** | Current constructor accepts NaN. |
| **W29** | `Wallet.Wallet(double)` | Check positive infinity initial balance is rejected. | **FAIL** | Current constructor accepts positive infinity. |
| **W30** | `Wallet.Wallet(double)` | Check negative infinity initial balance is rejected. | **FAIL** | Current constructor accepts negative infinity. |
| **W31** | `Wallet.addFunds` | Check positive infinity amount is rejected. | **FAIL** | Current addFunds accepts positive infinity. |
| **W32** | `Wallet.transferFunds` | Check full-balance transfer to null receiver does not deduct sender. | **FAIL** | Sender balance becomes 0.0 after failure. |
| **V01** | `Vehicle.Vehicle(int, VehicleType, Wallet)` | Verify id, type, and wallet object are stored. | **PASS** | Values are stored correctly. |
| **V02** | `Vehicle.Vehicle(int, VehicleType, double)` | Verify constructor creates wallet with given balance. | **PASS** | Wallet is created and balance is correct. |
| **V03** | `Vehicle.Vehicle` | Verify MOTORCYCLE type is stored. | **PASS** | Vehicle type is stored correctly. |
| **V04** | `Vehicle.Vehicle` | Verify MICROCAR type is stored. | **PASS** | Vehicle type is stored correctly. |
| **V05** | `Vehicle.Vehicle` | Verify TRUCK type is stored. | **PASS** | Vehicle type is stored correctly. |
| **V06** | `Vehicle.getVehicleId` | Verify getter returns vehicle id. | **PASS** | Getter returns correct id. |
| **V07** | `Vehicle.getVehicleType` | Verify getter returns vehicle type. | **PASS** | Getter returns correct type. |
| **V08** | `Vehicle.getWallet` | Verify getter returns same wallet object. | **PASS** | Same object reference is returned. |
| **V09** | `Vehicle.getBalance` | Verify balance reflects wallet add operation. | **PASS** | Updated wallet balance is reflected. |
| **V10** | `Vehicle.getBalance` | Verify balance reflects wallet deduction. | **PASS** | Updated wallet balance is reflected. |
| **V11** | `Vehicle.toString` | Check output contains vehicle id. | **PASS** | String contains vehicleId. |
| **V12** | `Vehicle.toString` | Check output contains vehicle type. | **PASS** | String contains vehicle type. |
| **V13** | `Vehicle.toString` | Check output contains wallet balance. | **PASS** | String contains walletBalance. |
| **V14** | `Vehicle.toString` | Check output reflects updated wallet balance. | **PASS** | String shows updated balance. |
| **V15** | `Vehicle.Vehicle(int, VehicleType, Wallet)` | Check null wallet is rejected. | **FAIL** | Constructor accepts null wallet. |
| **V16** | `Vehicle.Vehicle(int, VehicleType, Wallet)` | Check null vehicle type is rejected. | **FAIL** | Constructor accepts null vehicle type. |
| **V17** | `Vehicle.Vehicle(int, VehicleType, double)` | Check negative initial balance is rejected. | **FAIL** | Vehicle can be created with negative wallet balance. |
| **V18** | `Vehicle.Vehicle(int, VehicleType, double)` | Check NaN initial balance is rejected. | **FAIL** | Vehicle can be created with NaN wallet balance. |
| **V19** | `Vehicle.Vehicle(int, VehicleType, double)` | Check positive infinity initial balance is rejected. | **FAIL** | Vehicle can be created with positive infinity balance. |
| **V20** | `Vehicle.Vehicle(int, VehicleType, double)` | Check negative infinity initial balance is rejected. | **FAIL** | Vehicle can be created with negative infinity balance. |
| **V21** | `Vehicle.getBalance` | Check getBalance throws when wallet is null. | **PASS** | NullPointerException is thrown. |
| **V22** | `Vehicle.toString` | Check toString throws when wallet is null. | **PASS** | NullPointerException is thrown. |
| **PS01** | `ParkingSlot.constructor` | Verify constructor stores slot id. | **PASS** | Behavior matches expected result. |
| **PS02** | `ParkingSlot.constructor` | Verify constructor stores slot type. | **PASS** | Behavior matches expected result. |
| **PS03** | `ParkingSlot.constructor` | Verify constructor creates active slot. | **PASS** | Behavior matches expected result. |
| **PS04** | `ParkingSlot.constructor` | Verify constructor creates wallet. | **PASS** | Behavior matches expected result. |
| **PS05** | `ParkingSlot.constructor` | Verify constructor creates empty booking list. | **PASS** | Behavior matches expected result. |
| **PS06** | `ParkingSlot.constructor` | Verify constructor starts with zero balance. | **PASS** | Behavior matches expected result. |
| **PS07** | `ParkingSlot.activate/deactivate` | Verify deactivate makes slot inactive. | **PASS** | Behavior matches expected result. |
| **PS08** | `ParkingSlot.activate/deactivate` | Verify activate makes inactive slot active. | **PASS** | Behavior matches expected result. |
| **PS09** | `ParkingSlot.activate/deactivate` | Verify activate keeps already active slot active. | **PASS** | Behavior matches expected result. |
| **PS10** | `ParkingSlot.activate/deactivate` | Verify multiple deactivate calls keep slot inactive. | **PASS** | Behavior matches expected result. |
| **PS11** | `ParkingSlot.isCompatible` | Verify motorcycle compatibility with compact, regular, and large slots. | **PASS** | Behavior matches expected result. |
| **PS12** | `ParkingSlot.isCompatible` | Verify motorcycle is rejected for handicapped slot. | **PASS** | Behavior matches expected result. |
| **PS13** | `ParkingSlot.isCompatible` | Verify car compatibility with regular and large slots only. | **PASS** | Behavior matches expected result. |
| **PS14** | `ParkingSlot.isCompatible` | Verify bus compatibility with large slot only. | **PASS** | Behavior matches expected result. |
| **PS15** | `ParkingSlot.isCompatible` | Verify bicycle compatibility with all slot types. | **PASS** | Behavior matches expected result. |
| **PS16** | `ParkingSlot.isCompatible` | Verify microcar compatibility with compact and regular slots only. | **PASS** | Behavior matches expected result. |
| **PS17** | `ParkingSlot.isCompatible` | Verify truck is rejected by current compatibility matrix. | **PASS** | Behavior matches expected result. |
| **PS18** | `ParkingSlot.isCompatible` | Verify inactive slot is not compatible. | **PASS** | Behavior matches expected result. |
| **PS19** | `ParkingSlot.isAvailable` | Verify available slot with no booking returns true. | **PASS** | Behavior matches expected result. |
| **PS20** | `ParkingSlot.isAvailable` | Verify full overlap blocks availability. | **PASS** | Behavior matches expected result. |
| **PS21** | `ParkingSlot.isAvailable` | Verify requested start inside existing booking blocks availability. | **PASS** | Behavior matches expected result. |
| **PS22** | `ParkingSlot.isAvailable` | Verify requested end inside existing booking blocks availability. | **PASS** | Behavior matches expected result. |
| **PS23** | `ParkingSlot.isAvailable` | Verify requested time containing existing booking blocks availability. | **PASS** | Behavior matches expected result. |
| **PS24** | `ParkingSlot.isAvailable` | Verify adjacent booking starting at existing end is allowed. | **PASS** | Behavior matches expected result. |
| **PS25** | `ParkingSlot.isAvailable` | Verify adjacent booking ending at existing start is allowed. | **PASS** | Behavior matches expected result. |
| **PS26** | `ParkingSlot.isAvailable` | Verify time before existing booking is available. | **PASS** | Behavior matches expected result. |
| **PS27** | `ParkingSlot.isAvailable` | Verify time after existing booking is available. | **PASS** | Behavior matches expected result. |
| **PS28** | `ParkingSlot.isCompatible` | Verify compatible slot with overlap becomes incompatible. | **PASS** | Behavior matches expected result. |
| **PS29** | `ParkingSlot.isCompatible` | Verify compatible slot with adjacent booking remains compatible. | **PASS** | Behavior matches expected result. |
| **PS30** | `ParkingSlot.getWallet/getBalance` | Verify slot wallet balance updates after adding funds. | **PASS** | Behavior matches expected result. |
| **PS31** | `ParkingSlot.getWallet/getBalance` | Verify getWallet returns same wallet object. | **PASS** | Behavior matches expected result. |
| **PS32** | `ParkingSlot.constructor` | Check null slot id is rejected. | **FAIL** | Constructor accepts null slot id. |
| **PS33** | `ParkingSlot.constructor` | Check null slot type is rejected. | **FAIL** | Constructor accepts null slot type. |
| **PS34** | `ParkingSlot.isCompatible` | Check null vehicle type is rejected in compatibility check. | **PASS** | Behavior matches expected result. |
| **PS35** | `ParkingSlot.isAvailable` | Check null start time is rejected. | **PASS** | Behavior matches expected result. |
| **PS36** | `ParkingSlot.isAvailable` | Check null end time is rejected. | **PASS** | Behavior matches expected result. |
| **PS37** | `ParkingSlot.constructor` | Check empty slot id is rejected. | **FAIL** | Constructor accepts empty slot id. |
| **PS38** | `ParkingSlot.constructor` | Check blank slot id is rejected. | **FAIL** | Constructor accepts blank slot id. |
| **PS39** | `ParkingSlot.isAvailable` | Check inactive slot is not available. | **FAIL** | isAvailable returns true even when slot is inactive. |
| **PS40** | `ParkingSlot.isAvailable` | Check same start and end time is rejected. | **FAIL** | isAvailable accepts zero-length time range. |
| **PS41** | `ParkingSlot.isAvailable` | Check end time before start time is rejected. | **FAIL** | isAvailable accepts end time before start time. |
| **B01** | `Booking.constructor` | Verify constructor stores booking id. | **PASS** | Behavior matches expected result. |
| **B02** | `Booking.constructor` | Verify constructor stores vehicle object. | **PASS** | Behavior matches expected result. |
| **B03** | `Booking.constructor` | Verify constructor stores parking slot object. | **PASS** | Behavior matches expected result. |
| **B04** | `Booking.constructor` | Verify constructor stores start and end time. | **PASS** | Behavior matches expected result. |
| **B05** | `Booking.constructor` | Verify constructor stores amount. | **PASS** | Behavior matches expected result. |
| **B06** | `Booking.constructor` | Verify new booking status is ACTIVE. | **PASS** | Behavior matches expected result. |
| **B07** | `Booking.constructor` | Verify decimal amount is stored correctly. | **PASS** | Behavior matches expected result. |
| **B08** | `Booking.completeBooking` | Verify completeBooking changes status to COMPLETED. | **PASS** | Behavior matches expected result. |
| **B09** | `Booking.cancelBooking` | Verify cancelBooking changes status to CANCELLED. | **PASS** | Behavior matches expected result. |
| **B10** | `Booking.completeBooking` | Verify repeated complete keeps status COMPLETED. | **PASS** | Behavior matches expected result. |
| **B11** | `Booking.cancelBooking` | Verify repeated cancel keeps status CANCELLED. | **PASS** | Behavior matches expected result. |
| **B12** | `Booking.cancelBooking` | Check completed booking cannot be cancelled. | **FAIL** | Status changes from COMPLETED to CANCELLED. |
| **B13** | `Booking.completeBooking` | Check cancelled booking cannot be completed. | **FAIL** | Status changes from CANCELLED to COMPLETED. |
| **B14** | `Booking.toString` | Check toString contains booking id. | **PASS** | Behavior matches expected result. |
| **B15** | `Booking.toString` | Check toString contains amount. | **PASS** | Behavior matches expected result. |
| **B16** | `Booking.toString` | Check toString contains booking status. | **PASS** | Behavior matches expected result. |
| **B17** | `Booking.completeBooking` | Check toString contains completed status after completion. | **PASS** | Behavior matches expected result. |
| **B18** | `Booking.constructor` | Check null vehicle is rejected. | **FAIL** | Constructor accepts null vehicle. |
| **B19** | `Booking.constructor` | Check null parking slot is rejected. | **FAIL** | Constructor accepts null parking slot. |
| **B20** | `Booking.constructor` | Check null start time is rejected. | **FAIL** | Constructor accepts null start time. |
| **B21** | `Booking.constructor` | Check null end time is rejected. | **FAIL** | Constructor accepts null end time. |
| **B22** | `Booking.constructor` | Check negative amount is rejected. | **FAIL** | Constructor accepts negative amount. |
| **B23** | `Booking.constructor` | Check NaN amount is rejected. | **FAIL** | Constructor accepts NaN amount. |
| **B24** | `Booking.constructor` | Check positive infinity amount is rejected. | **FAIL** | Constructor accepts positive infinity amount. |
| **B25** | `Booking.constructor` | Check end time before start time is rejected. | **FAIL** | Constructor accepts end time before start time. |
| **B26** | `Booking.constructor` | Check same start and end time is rejected. | **FAIL** | Constructor accepts same start and end time. |
| **SYS01** | `ParkingSystem.add/setter` | Verify addVehicle stores vehicle in system list. | **PASS** | Behavior matches expected result. |
| **SYS02** | `ParkingSystem.add/setter` | Verify addParkingSlot stores slot in system list. | **PASS** | Behavior matches expected result. |
| **SYS03** | `ParkingSystem.add/setter` | Verify setUp resets singleton system state. | **PASS** | Behavior matches expected result. |
| **SYS04** | `ParkingSystem.getAvailableParkingSlots` | Verify available slots for car return only active compatible slots. | **PASS** | Behavior matches expected result. |
| **SYS05** | `ParkingSystem.getAvailableParkingSlots` | Verify no added slot returns empty list. | **PASS** | Behavior matches expected result. |
| **SYS06** | `ParkingSystem.getAvailableParkingSlots` | Verify overlapping booked slot is excluded from available list. | **PASS** | Behavior matches expected result. |
| **SYS07** | `ParkingSystem.book` | Verify valid car booking creates active booking and transfers amount. | **PASS** | Behavior matches expected result. |
| **SYS08** | `ParkingSystem.book` | Verify bus-large booking amount uses multipliers. | **PASS** | Behavior matches expected result. |
| **SYS09** | `ParkingSystem.book` | Verify microcar-compact booking amount is calculated correctly. | **PASS** | Behavior matches expected result. |
| **SYS10** | `ParkingSystem.book` | Verify bicycle-handicapped booking amount is calculated correctly. | **PASS** | Behavior matches expected result. |
| **SYS11** | `ParkingSystem.book` | Verify fractional duration uses truncated hour. | **PASS** | Behavior matches expected result. |
| **SYS12** | `ParkingSystem.book` | Check end time before start time is rejected. | **PASS** | Behavior matches expected result. |
| **SYS13** | `ParkingSystem.book` | Check same start and end time is rejected. | **PASS** | Behavior matches expected result. |
| **SYS14** | `ParkingSystem.book` | Check incompatible slot is rejected. | **PASS** | Behavior matches expected result. |
| **SYS15** | `ParkingSystem.book` | Check overlapping booking is rejected. | **PASS** | Behavior matches expected result. |
| **SYS16** | `ParkingSystem.book` | Verify adjacent booking on same slot is allowed. | **PASS** | Behavior matches expected result. |
| **SYS17** | `ParkingSystem.completeBooking/cancelBooking` | Verify completed booking settles 80 percent to slot and 20 percent remains in system. | **PASS** | Behavior matches expected result. |
| **SYS18** | `ParkingSystem.completeBooking/cancelBooking` | Verify cancelled booking refunds 90 percent and keeps 10 percent in system. | **PASS** | Behavior matches expected result. |
| **SYS19** | `ParkingSystem.book` | Check booking is not stored when payment fails. | **FAIL** | System stores booking before successful payment. |
| **SYS20** | `ParkingSystem.completeBooking/cancelBooking` | Check completed booking cannot be cancelled. | **FAIL** | Completed booking becomes CANCELLED. |
| **SYS21** | `ParkingSystem.completeBooking/cancelBooking` | Check cancelled booking cannot be completed. | **FAIL** | Cancelled booking becomes COMPLETED. |
| **SYS22** | `ParkingSystem.book` | Check null vehicle during booking is rejected. | **PASS** | Behavior matches expected result. |
| **SYS23** | `ParkingSystem.book` | Check null slot during booking is rejected. | **PASS** | Behavior matches expected result. |
| **SYS24** | `ParkingSystem.book` | Check less than one hour booking failure does not store booking. | **FAIL** | Zero-amount failed booking remains in system list. |
| **SYS25** | `ParkingSystem.book` | Check null system wallet booking failure does not store booking. | **FAIL** | Booking remains in system list when system wallet is null. |
| **SYS26** | `ParkingSystem.completeBooking/cancelBooking` | Check null booking completion is rejected. | **PASS** | Behavior matches expected result. |
| **SYS27** | `ParkingSystem.completeBooking/cancelBooking` | Check null booking cancellation is rejected. | **PASS** | Behavior matches expected result. |
| **SYS28** | `ParkingSystem.completeBooking/cancelBooking` | Check repeated completion does not pay twice. | **PASS** | Behavior matches expected result. |
| **SYS29** | `ParkingSystem.completeBooking/cancelBooking` | Check repeated cancellation does not refund twice. | **PASS** | Behavior matches expected result. |
| **SYS30** | `ParkingSystem.addVehicle` | Check null vehicle cannot be added to system. | **FAIL** | System accepts null vehicle in vehicle list. |
| **SYS31** | `ParkingSystem.addParkingSlot` | Check null parking slot cannot be added to system. | **FAIL** | System accepts null parking slot in slot list. |

---

## B) Defects List

### **Defect ID: BUG-01**

* **Class.Method:** `Wallet.Wallet(double)`
* **Description:** The constructor accepts negative, NaN, and infinite initial balances.
* **Suggested Fix:** Validate initial balance and reject values below 0, NaN, and infinity.

### **Defect ID: BUG-02**

* **Class.Method:** `Wallet.transferFunds(Wallet,double)`
* **Description:** The sender balance is deducted before confirming that the receiver wallet is not null.
* **Suggested Fix:** Check receiver wallet before deducting funds; perform transfer atomically.

### **Defect ID: BUG-03**

* **Class.Method:** `Wallet.addFunds(double)`
* **Description:** The method accepts positive infinity as a valid amount.
* **Suggested Fix:** Reject NaN and infinite values before updating balance.

### **Defect ID: BUG-04**

* **Class.Method:** `Vehicle.Vehicle(int, VehicleType, Wallet)`
* **Description:** The constructor accepts null wallet and null vehicle type.
* **Suggested Fix:** Add null checks for wallet and vehicle type.

### **Defect ID: BUG-05**

* **Class.Method:** `Vehicle.Vehicle(int, VehicleType, double)`
* **Description:** The constructor relies on Wallet and allows invalid initial balance values.
* **Suggested Fix:** Validate the initial balance or use a fixed Wallet constructor validation.

### **Defect ID: BUG-06**

* **Class.Method:** `ParkingSlot.ParkingSlot(String, ParkingSlotType)`
* **Description:** The constructor accepts null, empty, or blank slot IDs and null slot type.
* **Suggested Fix:** Validate slotId and slotType before assignment.

### **Defect ID: BUG-07**

* **Class.Method:** `ParkingSlot.isAvailable(LocalDateTime,LocalDateTime)`
* **Description:** The method returns true even when the slot is inactive.
* **Suggested Fix:** Return false when the slot is not active.

### **Defect ID: BUG-08**

* **Class.Method:** `ParkingSlot.isAvailable(LocalDateTime,LocalDateTime)`
* **Description:** The method accepts invalid time ranges such as equal start/end and end before start.
* **Suggested Fix:** Validate that start time is strictly before end time.

### **Defect ID: BUG-09**

* **Class.Method:** `Booking.Booking(...) `
* **Description:** The constructor accepts null vehicle, null slot, null start/end time, invalid amount, and invalid time range.
* **Suggested Fix:** Add null, amount, and time range validation in the constructor.

### **Defect ID: BUG-10**

* **Class.Method:** `Booking.completeBooking/cancelBooking`
* **Description:** A completed booking can be cancelled and a cancelled booking can be completed.
* **Suggested Fix:** Protect terminal states and reject invalid status transitions.

### **Defect ID: BUG-11**

* **Class.Method:** `ParkingSystem.book(...) `
* **Description:** A booking is added to the system list before payment succeeds.
* **Suggested Fix:** Transfer payment first or roll back booking insertion on failure.

### **Defect ID: BUG-12**

* **Class.Method:** `ParkingSystem.book(...) `
* **Description:** Failed bookings caused by zero amount or null system wallet remain stored.
* **Suggested Fix:** Validate amount and system wallet before creating/storing booking.

### **Defect ID: BUG-13**

* **Class.Method:** `ParkingSystem.completeBooking/cancelBooking`
* **Description:** The system allows invalid transitions after completion or cancellation.
* **Suggested Fix:** Check booking status before settlement or refund.

### **Defect ID: BUG-14**

* **Class.Method:** `ParkingSystem.addVehicle/addParkingSlot`
* **Description:** The system accepts null vehicles and null parking slots.
* **Suggested Fix:** Reject null inputs in addVehicle and addParkingSlot.

---

## C) Individual Contribution

* **Md Musfiqur Rahman:** Worked on WalletTest and VehicleTest, reviewed failed test logs, and helped prepare the final report summary.
* **Abdullah Al Masud:** Worked on ParkingSlotTest, including compatibility, availability, and edge-case scenarios.
* **Sharmin Sultana Liza:** Worked on BookingTest, including constructor, status transition, and toString test cases.
* **Kaium Al Limon:** Worked on ParkingSystemTest, including booking flow, payment/refund behavior, and system-level defect-revealing scenarios.

---

## Test Execution Summary

| Test Class | Total Tests | Passed | Failed |
| --- | ---: | ---: | ---: |
| WalletTest | 32 | 25 | 7 |
| VehicleTest | 22 | 16 | 6 |
| ParkingSlotTest | 41 | 34 | 7 |
| BookingTest | 26 | 15 | 11 |
| ParkingSystemTest | 31 | 24 | 7 |
| **Total** | **152** | **114** | **38** |

The failed test cases are intentional defect-revealing tests. They show missing validation, invalid state transitions, and inconsistent state updates in failure scenarios.
