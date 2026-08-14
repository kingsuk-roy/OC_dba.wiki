# At first one main schema have to create:

## “SHADMIN” user got created also connected from this user.

<img width="553" height="315" alt="image" src="https://github.com/user-attachments/assets/ca48900e-ff06-431b-963b-129addc33d49" />

## Will create three table from this schema, emp table got created.

<img width="778" height="665" alt="image" src="https://github.com/user-attachments/assets/9dd07b93-2d7c-4ad6-a191-726144e1ce70" />

## There are three tables ownership of this ‘shaadmin’ schema.

<img width="789" height="350" alt="image" src="https://github.com/user-attachments/assets/4902626a-97b0-4dd9-a30c-f4e2846c73dc" />


## Now logged in from sys user and create public synonym for all the table.

<img width="888" height="471" alt="image" src="https://github.com/user-attachments/assets/fb066e29-3a7e-45aa-8b58-8d3934b3dedf" />

## Now  we get to see that synonyms are created or from db_synonyms view. Here its reflecting that 

<img width="940" height="203" alt="image" src="https://github.com/user-attachments/assets/4737aa99-9a21-4d86-b9ad-4546efb12412" />

## Now assign some user for access the table for some activity.

**So providing ‘tommy’ user only for select, insert and update on ‘DEPT’ table.**

<img width="940" height="703" alt="image" src="https://github.com/user-attachments/assets/2c21de86-b691-4170-9cb8-4ecca7c01a31" />


**Here ‘jon’ user only provide select privilege to ‘emp’ table, when user going to insert it through error.**

<img width="940" height="928" alt="image" src="https://github.com/user-attachments/assets/3ee34587-4509-41e4-ab79-aa3bc17ab1ec" />

**Like that way managing the privilege and permission inside the DB.**