This page documents the Booking class


##Booking Class

>The class can be imported into any php code by providing the path to access 
the booking.php file within the src subfolder, eg:

>include_once('src_folder_path/booking.php');

>once imported, a new booking object can be instantiated using the default constructor, eg:
>$newBooking = Booking();

>This newly created $newBooking object can then be used to add new bookings by calling the addBooking() function 
of the Booking class as such:
>$newBooking->addBooking(($EquipID,$labID, $studID);

>where:  
        > EquipID unique ID of equipment by a user
	> labID unique ID of lab where equipment is stored
	> studID unique ID of the student who booked equipment>