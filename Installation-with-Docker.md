# Installation with Docker
1. Open `config.js`
2. Modify this line:
    ```javascript
    database: 'mongodb://localhost:27017/node-rest',
    ```
    to
    ```javascript
    database: 'mongodb://mongo:27017/node-rest',
    ```
    ![change_code](https://i.ibb.co/KN5Dmwz/Screenshot-from-2021-03-11-11-51-39.png)

3. Docker command
    ```bash
    # Build the docker image
    $ make docker
    ```
    ![make_docker](https://i.ibb.co/DpRc0QZ/Screenshot-from-2021-03-11-11-52-51.png)

    You can check the docker images
    ```bash
    $ docker images
    ```
    ![docker_images](https://i.ibb.co/9cBWxYd/Screenshot-from-2021-03-11-11-57-15.png)

    ```bash
    # Run
    $ make run
    ```
    ![make_run](https://i.ibb.co/LvYBTms/Screenshot-from-2021-03-11-11-54-43.png)

    ```bash
    # Stop
    $ make stop
    ```
    ![make_stop](https://i.ibb.co/ZxjpQHF/Screenshot-from-2021-03-11-11-55-39.png)