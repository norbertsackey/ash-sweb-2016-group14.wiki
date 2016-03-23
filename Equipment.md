This page documents the Equipment class


###Equipment Class

>The class can be imported into any php code by providing the path to access 
the Equipment.php file within the src subfolder, eg:

>include_once('src_folder_path/Equipment.php');

>once imported, a new Equipment object can be instantiated using the default constructor, eg:
>$newEquipment = Equipement();

>This newly created $newEquipment object can then be used to add new lab Equipmeent or tools by calling the addEquipment() function of the Equipment class as such:
>$newEquipment->addEquipment($name, $descrip, $price, $category, $manufacturer, $availQuantity, $totalQuantiy, $status, $supplierID);
 
>where
        *name represents the name of the equipment
	*descrip represents a description of the equipment
	*price represents the price of the equipment 
	*category represents the type of equipment(eg.utility tool,electrical,computer)
	*manufacturer represents the manufacturer of that equipment
	*availQuantity is the available quantity of the equipment
	*totalQuantity is the overall quantity of the equipment including the booked ones
	*status  informs whether any of that equipment is booked/available
	*supplierID is the unique ID of supplier of that equipment