**Make sure Python 3.4+ and pip are installed**

### Step 1 - download
#### Linux 
`wget https://github.com/mpsparrow/applesauce/archive/master.zip` and unzip `unzip master.zip`
#### Windows
[download](https://github.com/mpsparrow/applesauce/archive/master.zip) and unzip 
#### git clone
`git clone -b master https://github.com/mpsparrow/applesauce`

### Step 2 - install
`pip install -r requirements.txt`

### Step 3 - config
Open `config.ini` and add your Discord token.

### Step 4 - database
Create a MongoDB database and put the connection information into `config.ini` under `MongoDB`. If you need to install MongoDB, reference https://docs.mongodb.com/manual/installation/

### Step 5 - run 
`python run.py` 

Check out run arguments [HERE](https://github.com/mpsparrow/applesauce/wiki/Troubleshooting#args)