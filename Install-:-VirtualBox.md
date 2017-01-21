# Windows, Linux, Mac OS : Plain VirtualBox

<b>VIDEO TUTORIAL :</b> https://www.youtube.com/watch?v=kENOPPTA0Xg

- You know what to do with this if you know what VirtualBox is.
    - Shinobi-12-29-2016.ova
    https://mega.nz/#!rkZQHQBT!9gTBRwUU5UGpOvtBUAMUUVAJhEaW5zrDMs8MgaN1JNo
        - `Username : shinobi`
        - `Password : night`

1. Once logged in 

    ```
    cd shinobi
    ```

2. Start server.
    
    ```
    pm2 start camera.js
    ```
    
3. Open up `http://localhost:8080` in your browser.
    - *Note :* if you are installed on a remote computer open up the IP in your web browser.
        - `Username : ccio@m03.ca`
        - `Password : password`

- To get your IP you can run the following command.

    ```
    ifconfig
    ```