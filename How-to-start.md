## Prerequisites
- Clone repository with : `git clone https://github.com/matkrasinski/ITConfScheduler.git`

- Using IDE, for example Intellij, load Maven project 

***

## Steps

1. Before running the application you need to fill in the required fields in `application.yaml`:

![image](https://github.com/matkrasinski/ITConfScheduler/assets/101408187/b60da47c-b86c-4186-a218-1fa8dd7bafd5)
 
***

2. Fields you need to fill in are:
- Path to your H2 database on your local machine `url`
- Username and password to your database `username`, `password`

- There are two fields responsible for the application to work correctly, which are `key` and `maxSize`. First one grants access to the organizer of the conference to specific resources, such as statistics from lectures and displaying all registered users. The second one stands for the maximum lecture capacity.   
- Example `application.yaml` file should look like this:

![image](https://github.com/matkrasinski/ITConfScheduler/assets/101408187/a8da8e7e-4d74-497a-98c6-7a237074e4c5)

***

3. After providing neccessary values, you can now run application using Maven : `mvn spring-boot:run`

***

## Notes
- The application should be running on port 8080


