## Purpose: Martingale has 3 firestore collections, Users, Jobs, and Parts Lists. Each of these collections use a number of subcollections to store data for easy access within the app. 

## Database Diagram: 


## Collections and Documents
Users collection: stores the required information for all users, as well as their user role and whether they've created their profile yet
     Contractor subcollection: stores additional info needed for a contractor account
     Owner subcollection: stores additional info needed for an owner account
     Vessel subcollection: stores simple information on all boats assigned to a user, as well as a pointer to their parts_list collection
Jobs colleciton: information on a job, including time created/assigned/completed, job details, assigned contractor, boat owner, and a reference to the boat the job is assigned to
     Subtask subcollection: stores information on the sub tasks for a job, the smaller components that make up a completed service request. 
Parts_list collection: contains a reference to the boat this list applies to, and a dynamic list of parts for the boat


## Fields and Data Types

Users
- email: string
- photo_url: Image Path
- uid: string
- created_time: DateTime
- phone_number: string
- display_name: string
- user_role: string
- is_created: boolean
     Owner subcollection:
     - marina_address: string
     Contractor subcollection:
     - insurance_company: string
     - insurance_policy_num: string
     - years_experience: Integer
     - license_number: string
     - service_area: string
     - availability: string
     - expertise: List<string>
     Vessels subcollection: 
     - vessel_name: string
     - hull_id: string
     - owner_name: string
     - home_port: string
     - parts_reference: Doc Reference (parts_list)

Jobs collection:
- title: string
- time_created: DateTime
- time_assigned: DateTime
- time_completed: DateTime
- description: string
- boat_name: string
- boat_owner: string
- assigned_to: string
- media: List <Image Path>
- status: string
- owner_number: string
- contractor_details: string
- boat_reference: Doc Reference (vessels)
- videomedia: List < Video Path >
- job_ID: string
     Subtask subcollection:
     - assigned_contractor: string
     - job_description: string
     - boat_number: integer
     - boat_name: string
     - contractor_notes: string
     - status: string
     - media: List <Image Path>
     - subtask_ID: string
     - parent_ID: string
     - subtask_title: string

Parts_list collection:
- boat_reference: Doc Reference (vessels)
- parts List<Data (part)>


## JSON Schemas attached
[parts_list.json](https://github.com/user-attachments/files/24202722/parts_list.json)
[task_schema.json](https://github.com/user-attachments/files/24202730/task_schema.json)
[user_schema.json](https://github.com/user-attachments/files/24202740/user_schema.json)
