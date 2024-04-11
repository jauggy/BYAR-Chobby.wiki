# Launching Multiple Chobbies
## 1. Setup a new data folder
Inside your Beyond All Reason folder, create a folder called `data2` next to your `data` folder. Create symlinks inside your `data2` folder that point to `engine, pool, packages, rapid, maps, games` from `data`.

<details>
  <summary>Windows commands for symlinks</summary>
  
Open a command prompt on the data2 folder and run the commands below. You may need to launch the command prompt with admin privileges.
  
  ```
 mklink /d .\engine ..\data\engine
mklink /d .\maps ..\data\maps
mklink /d .\pool ..\data\pool
mklink /d .\games ..\data\games
mklink /d .\packages ..\data\packages
mklink /d .\rapid ..\data\rapid
  ```
  
</details>

Next copy `springsettings.cfg` and `chobby_config.json` from the original folder to the new folder.

## 2. Launch Chobby from your new data folder
Open a command prompt on the data2 folder and run the commands below but replace with your latest engine version. The latest engine version can be found in the `data/engine` folder. 
<details>


  <summary>Windows commands for launching chobby</summary>
  
  ```
set enginever=105.1.1-2449-gf1234a9 bar
".\engine\%enginever%\spring.exe" --isolation --write-dir . --menu rapid://byar-chobby:test
  ```
  
</details>

<details>


  <summary>Linux commands for launching chobby</summary>
  
  ```
./engine/{version}/spring -isolation -write-dir $PWD -menu rapid://byar-chobby:test
  ```
  
</details>

You can repeat these steps and create multiple data folders and be able to launch multiple chobbies.