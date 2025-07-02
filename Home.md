# Setups

## setup you pc :

---
### Step 1 : do you have _python_ ?
press `win + R`
type `cmd` and enter 
then run :

```cmd
python --version
```

if you have  `Python 3.x.x` then you are good to go to step 2 .
if not , install python in [Python](https://www.python.org/downloads/)
%% watch YouTube video tutorial about [how to sit it up](https://www.youtube.com/results?search_query=how+to+setup+python+on+windows) %%

---
### Step 2 : do you have Node.js ?
press `win + R`
type `cmd` and enter 
then run :

```cmd
node -v
```

if you have  `v18.x.x` then you are good to go to step 3 .
if not , install node in [Node.js](https://nodejs.org/en/download)
%% watch YouTube video tutorial about [how to sit it up](https://www.youtube.com/results?search_query=how+to+setup+node+js+on+windows) %%

---
### Step 3 (last) : do you have git ?
press `win + R`
type `cmd` and enter 
then run :

```cmd
git --version
```

if you have  `git version 2.x.x` then you are good to go .
if not , install Git in [Git](https://git-scm.com/downloads)
%% watch YouTube video tutorial about [how to sit it up](https://www.youtube.com/results?search_query=how+to+setup+git+on+windows) %%

---

## Setup files :

---
press `win + R`
type `cmd` and enter 
then run :

```cmd
cd desktop
```

```cmd
git clone https://github.com/Yacine20elfadili/NewsBlog.git
```

Now in Desktop , you should see a new folder called 'NewsBlog' .

---

## Setup Keys and stuff :

Go to 'NewsBlog'  , enter it 
Select **address bar** (or **path bar**) and type `cmd` and enter
a cmd windows will appear  , keep it through the following steps :  

---
### Step 1 :
look for a good news website > go to main page > copy link 
then run in the cmd :

```cmd
echo NEWS_WEBSITE_URL="https://www.AnyNewsWebsite.com/latest-news" > .env
```
%% replace (https://www.AnyNewsWebsite.com/latest-news) with the link you copied  %%

---

### Step 2 :
To get Gemini API key you need to go here [GeminiAPI](https://aistudio.google.com/apikey)
Click on `Create API key` button 
Select `Gemini API` and click `Create API key in existing project`
then copy the key and save it in a safe place , do not share it with others!!!
then run in the cmd :

```cmd
echo API_KEY="ABCDEFGHIJKLMNOPQRSTUVWXYZ" >> .env
```
%% replace (ABCDEFGHIJKLMNOPQRSTUVWXYZ) with the Key you copied  %%

---

### Step 3 :
To get an app password for Gmail (which is required for nodemailer), follow these steps:
1. Go to your [Google Account settings](https://myaccount.google.com/)
2. Click on "Security" in the left sidebar
3. Under "Signing in to Google", enable "2-Step Verification" if not already enabled
4. Follow the setup process
5. Go back to Security settings
6. Under "Signing in to Google", click on "2-Step Verification"
7. At the bottom, click on "App passwords"
8. Select "Mail" for the app and "Other" for device
9. Enter a custom name like "Node.js App" or "My Email Script"
10. Click "Generate"
11. **Copy the 16-character password** (it will look like: `abcd efgh ijkl mnop`)
12. then copy the password and save it in a safe place , do not share it with others!!!
13. then run in the cmd :

```cmd
echo GMAIL_APP_PASSWORD="aaaa bbbb cccc dddd" >> .env
```
%% replace (aaaa bbbb cccc dddd) with the Password you copied  %%

---

### Step 4 (last) :

run in thefollowing cmds :
run :

```cmd
echo GMAIL_ADDRESS="example@gmail.com" >> .env
```
%% replace (example@gmail.com) with your actual Gmail %%

run :

```cmd
echo ENABLE_GIT_PUSH=choice >> .env
```
%% replace (choice) with your actual choice ('true' or 'false') , if you want to use GitHub Pages you need to enable this choice %%

run :
```cmd
del News\* /Q
```

run :
```cmd
echo [] > NewsList.json
```

%% Keep the cmd window , we still need it %%

---

## Setup library :

in the cmd that you still have 
run :

```cmd
npm install puppeteer-real-browser @google/genai dotenv nodemailer
```

if you do not have a file called `package.json` then run :

```cmd
npm init -y
```

add this line :

```cmd
"type": "module",
```

after the `"main":"xxxxx",`

%% keep the cmd open for the last next step%%

---

## Run a test :

in the same cmd that you have still open 
run :

```cmd
node GetNews.js
```

and watch the magic!!!!
if you have some error ask ChatGPT not me ^-^

after it finish
1. In the command prompt, type:
    
    ```
    python -m http.server 8000
    ```
    
2. Press Enter
3. You'll see: `Serving HTTP on :: port 8000 (http://[::]:1337/) ...`
4. Open your web browser
5. Go to: `http://localhost:1337
6. Your news dashboard will load!
7. to stop hosting the dashboard go to cmd windows and press `Ctrl + C`
