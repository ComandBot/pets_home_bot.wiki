classDiagram
direction BT
class consultations {
   text definition
   varchar(255) type_consultation
   integer shelter_id
   integer id
}
class contacts {
   varchar(255) phone_number
   integer pet_user_id
   integer id
}
class owners {
   timestamp(6) date_delivery
   integer test_period
   integer pet_user_id
   integer pet_id
}
class pets {
   varchar(255) pet_name
   integer shelter_id
   integer id
}
class pets_avatars {
   oid data
   text description
   integer pet_id
   integer id
}
class pets_user {
   integer chat_id
   integer id
}
class reports {
   text behaviour
   text condition
   timestamp(6) date_report
   text diet
   boolean is_viewed
   oid photo
   integer pet_id
   integer pet_user_id
   integer id
}
class shelter_info {
   text definition
   varchar(255) type_info
   integer shelter_id
   integer id
}
class shelters {
   text description
   varchar(255) name_shelter
   varchar(255) pet_type
   oid scheme
   integer id
}
class volunteers {
   integer chat_id
   integer work_user_id
   integer id
}

consultations  -->  shelters : shelter_id:id
contacts  -->  pets_user : pet_user_id:id
owners  -->  pets : pet_id:id
owners  -->  pets_user : pet_user_id:id
pets  -->  shelters : shelter_id:id
pets_avatars  -->  pets : pet_id:id
reports  -->  owners : pet_id, pet_user_id
reports  -->  pets : pet_id:id
shelter_info  -->  shelters : shelter_id:id
volunteers  -->  pets_user : work_user_id:id
