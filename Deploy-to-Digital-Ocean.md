## Add Github Project to Existing API Project in DO
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go into TheBoardgameApp-API folder `cd TheBoardgameApp-API`
1. Add front-end project to the folder `git clone 
https://github.com/ZennaLiang/TheBoardgameApp-front.git`
1. Go into TheBoardgameApp-front `cd TheBoardgameApp-front`
   + Should be in _~/TheBoardgameApp-API/TheBoardgameApp-front_ now 
1. Install npm packages `npm i`
1. Install express compression `npm install express compression`
1. Add missing .env file `sudo touch .env`
1. Edit .env file `sudo vim .env`
   1. Copy and paste from project .env to this file 
      ```javascript
      REACT_APP_API_URL=http:/api // becuz backend is the same 
      REACT_APP_GOOGLE_CLIENT_ID=yourGoogleClientId.apps.googleusercontent.com
      REACT_APP_FACEBOOK_APP_ID=0000000000000
      ```   
   1. Press `ESC` to exit edit mode
   1. Type `:wq` then `Enter` to save and quit
1. Update sites-available
   1. Go to folder `cd /etc/nginx/sites-available`
   1. Open default file `sudo vim default`
   1. Press `i` to edit file
   1. Add code block location under the first location code block 
      ```javascript
      location /api { // this /api route can be changed
        proxy_pass http://localhost:8080;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;

      location / { 
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
       }
      ```
   1. Press `ESC` to exit edit mode
   1. Type `:wq` then `Enter` to save and quit
   1. Test if the file works `sudo nginx -t`
   1. Restart to apply changes `sudo systemctl restart nginx`
1. Go back to root _fsadmin@BgAppDroplet:~$_ with `cd`
1. Build npm app `npm run build`
1. Start server `pm2 start npm -- start`
1. Restart server.js `pm2 restart server.js`

## Update App From Github to Digital Ocean
1. Login as fsadmin `ssh fsadmin@000.00.00.00`
1. Go into TheBoardgameApp-front `cd TheBoardgameApp-front`
1. Pull the updated file from github `git pull`
1. Download npm packages `npm i`
1. Build npm app `npm run build`
1. Start server `pm2 start npm -- start`
1. Restart server.js `pm2 restart server.js`
Too Much RAM Usage?
[Swap File Tutorial](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-18-04)
Maintain Swap File
* Use `free -h` to check swapfile memory usage
* If memory is too high `swapoff -a`
* Wait 30 seconds for memory to free up
* Use `swapon -a` to re-enable swapfile for extra memory
