On windows:

```batch
if not exist .\MysticMods mkdir MysticMods
cd MysticMods
git clone --recursive https://github.com/MysticMods/Blockcraftery.git
cd Blockcraftery
git submodule update --init --recursive
cd ..
git clone --recursive https://github.com/MysticMods/MysticalLib.git
cd MysticalLib
git submodule update --init --recursive
cd ..
copy .\Blockcraftery\gradlew gradlew
copy .\Blockcraftery\gradlew.bat gradlew.bat
mkdir gradle
cd gradle
mkdir wrapper
cd ..
copy .\Blockcraftery\gradle\wrapper\*.* .\gradle\wrapper\
copy ..\mm.settings.gradle.txt settings.gradle
SET JAVA_HOME="F:\programs\AdoptOpenJDK\jdk-8.0.202.08\"
SET JAVA_OPTS="-d64"
gradlew build
pause
```

Adapt for your needs when it comes to paths.