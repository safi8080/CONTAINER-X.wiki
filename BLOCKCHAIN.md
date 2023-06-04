------------------------------------------------------------------------------------------------
In order to ensure a seamless and efficient transaction, all parties involved, namely the Cargo 
Owner, ContainerX, and Froicadona, have agreed to employ both smart containers and smart 
contracts within the cold chain logistics operations. This integration offers several advantages, 
including improved quality control, reduced risks, enhanced operational efficiency, and increased 
trust among all parties involved .............

Please refer to the report for details click below
------------------------------------------------------------------------------------------------
https://drive.google.com/file/d/1o-VdCN32hpB_XqEJFGeCppOkV40A8yKe/view?usp=sharing
------------------------------------------------------------------------------------------------



//INDUSTRY 4.0 ENABLING TECHNOLOGIES
//Smart Contract for Smart Container and Cold Chain Logistics

//Team
//Muhammad Safi Ullah
//Ayodeji Samuel Binuyo
//Mayco Erano
//MD Humayun Kabir

// SPDX-License-Identifier: GPL-3.0
pragma solidity ^0.8.0;

contract ColdChainLogistics {
    string public X_Container = "The Container with Full of Possibilities. This is a smart contract where you can track and pay your container shipment";

    struct Shipment {
        string cargo_ID;
        string current_Carrier;
        uint256 temperature;
        uint256 humidity;
        uint256 imu;
        string fire_alarm;
        string door_status;
        string GPS_location;
        string Real_time_clock;
        string comment;
    }

    mapping(string => Shipment) public check_shipment;
    mapping(address => uint256) public pendingPayments;

    // Event
    event ShipmentCreated(string shipment_ID, string cargo_ID);
    event ShipmentTransferred(string shipment_ID, string past_carrier, string current_carrier);
    event SensorDataReceived(string shipment_ID, uint256 temperature, uint256 humidity, uint256 imu, string fire_alarm, string door_status, string GPS_location, string Real_time_clock, string comment);
    event Deposit(address indexed depositor, uint256 amount);
    event Withdrawal(string shipment_ID, uint256 start_location, uint256 end_location, address indexed recipient, uint256 amount);
    event PaymentPending(address indexed payer, uint256 amount);

    // Function to create a shipment
    function b_Create_Shipment(string memory shipment_ID, string memory cargo_ID) public {
        check_shipment[shipment_ID].cargo_ID = cargo_ID;
        emit ShipmentCreated(shipment_ID, cargo_ID);
    }

    // Function to send Ether to another address
    function d_payment(string memory shipmentID, uint256 start_location, uint256 end_location, address payable recipient) external {
        uint256 amount = (end_location > start_location) ? (end_location - start_location) : (start_location - end_location);
        require(amount <= address(this).balance, "Insufficient contract balance");

        // Check if the comment is bad
        if (keccak256(bytes(check_shipment[shipmentID].comment)) == keccak256(bytes("bad"))) {
            pendingPayments[msg.sender] += amount;
            emit PaymentPending(msg.sender, amount);
        } else {
            recipient.transfer(amount);
            emit Withdrawal(shipmentID, start_location, end_location, recipient, amount);
        }
    }

    // Function to receive sensor data (temperature, humidity, imu, fire alarm, door status, GPS location, Real-time clock, comment)
    function c_Receive_Sensor_Data(string memory shipment_ID, uint256 temperature, uint256 humidity, uint256 imu, string memory fire_alarm, string memory door_status, string memory GPS_location, string memory Real_time_clock, string memory comment) public {
        check_shipment[shipment_ID].temperature = temperature;
        check_shipment[shipment_ID].humidity = humidity;
        check_shipment[shipment_ID].imu = imu;
        check_shipment[shipment_ID].fire_alarm = fire_alarm;
        check_shipment[shipment_ID].door_status = door_status;
        check_shipment[shipment_ID].GPS_location = GPS_location;
        check_shipment[shipment_ID].Real_time_clock = Real_time_clock;
        check_shipment[shipment_ID].comment = comment;
        emit SensorDataReceived(shipment_ID, temperature, humidity, imu, fire_alarm, door_status, GPS_location, Real_time_clock, comment);
    }

    // Function to deposit Ether
    function _deposit_wallet() external payable {
        emit Deposit(msg.sender, msg.value);
    }

    // Function to get the contract's balance
    function check_wallet() public view returns (uint256) {
        return address(this).balance;
    }


    // Receive function to accept Ether
    receive() external payable {}

    // Fallback function to receive Ether when no specific function is called
    fallback() external payable {}
}