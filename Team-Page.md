### The Teams Page allows users to view, edit, and manage their saved Pokémon teams.

***

## Key Features
### View Saved Teams

Displays all teams that have been saved using the Home Page.


Each team includes:

* A list of Pokémon with their names and images.

* A Delete Button to remove a team.
![image](https://github.com/user-attachments/assets/0eed8196-0d38-4ff1-b2c0-01864352b0fd)


***
### Edit Pokémon

Allows users to modify the details of individual Pokémon in a team.
![image](https://github.com/user-attachments/assets/d29911ad-f1fa-40b4-a38f-2e5bc1ebeac2)


By pressing the 'Edit' button, users can:

* Edit the name of the Pokémon.

* Update the image URL.

* Changes are saved directly to the database and reflected on the UI.
![image](https://github.com/user-attachments/assets/ff1b1a00-568d-4ef5-b17f-eca4d15b72a0)


***
### Delete Teams

Teams can be deleted entirely with a single click.

This action removes the team both locally and from the mongoDB database.
![image](https://github.com/user-attachments/assets/7ba2bc7d-9416-44bc-a3ca-09928f1a50df)

***

### Technical Notes
Backend Integration: Teams are fetched from and saved to a RESTful API hosted locally (http://localhost:4000).

State Management: useState and useEffect are used for managing teams and lifecycle events.

UI Components:
* React-Bootstrap: Used for modals, cards, buttons, and forms.

* Axios: Handles HTTP requests for CRUD operations.