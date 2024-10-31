

# Getting started

> [!TIP]
> InvasivesBC is Equipped with Docker images to run in local environments. Here is a few small steps to get containers running locally

<img width="1000" alt="Docker Desktop images" src="https://github.com/user-attachments/assets/a3f30139-38de-462b-bdf9-7f1b072ebc09">

*[ Fig 1. Docker images running ]*

## Populating .env / Running Docker

1. Copy the [sample](../blob/dev/.env.template) into a new `.env` file and populate the values. Some defaults are already assigned to the docker-compose.
2. In your CLI, run `make docker` or `docker-compose -f docker-compose.local.yml watch` from the root folder

## Connecting to the Database

3. Login to PGAdmin from [localhost:5050](localhost:5050) and login with the default values user: `admin@invasives.com`, pwd: `admin`.
4. Create a database connection by going to `Object Explorer` -> *right-click* `Servers` -> `Register` -> `Server`.

Fill out the Registration page, as follows

<img width="450" alt="General Settings" src="https://github.com/user-attachments/assets/2dd358fc-703c-42f2-9678-a4cce128d1c3" >

*[ Fig 2. General Settings]*


<img width="450" alt="Connection settings" src="https://github.com/user-attachments/assets/8b13705e-fc60-4aaa-b026-2aa7a7e02dd0" >

*[ Fig 3. Connection Settings ]*

You should now be connected to your database. If issues persist, cross reference your `.env` file.

## Settings up your App Access

1. From the Server list in PGAdmin, go to `Servers` -> `{Connection Name}` -> `Databases` -> `invasivesbc` -> `tables` -> *right-click* `user_role` -> `View/Edit Data` -> `All Rows`
2. Find the row with `role_id: 18`, change its value to an unused value and save.
3. Find role_description `Master Administrator` change its `role_id` to `18` and save.
4. Go to [localhost:3000](localhost:3000), sign-in using your IDIR then `Request Access`

![image](https://github.com/user-attachments/assets/39d8e804-7d09-424f-8331-aaee13342f38)

*[ Fig 4. Request Access ]*

1. Populate the fields and submit your request. 
2. Return to your PGAdmin instance.
3. From the table `access_request`, set column `status` to `APPROVED`, save.

<img alt="Status column approved" src="https://github.com/user-attachments/assets/8a162e8e-9c84-4ff3-868e-b0b0a6cecdc3" >

*[ Fig 5. Status column set to APPROVED ]*


4. Go to table `application_user`, set `activation_status` to `1`, save. 


<img alt="Activation_status column" src="https://github.com/user-attachments/assets/409f2cf3-65c5-4097-becd-4624cecbca88" >

*[ Fig 6. activation_status column set to 1 ]*


5. Go to table `user_access`, add a new row with the following values, save.


<img alt="Activation_status column" src="https://github.com/user-attachments/assets/78652ffc-4a45-4fe1-86ae-aa19e157f2a8" >

*[ Fig 7. New user_access row]*


Your Docker containers are now setup and you can continue using the application!
