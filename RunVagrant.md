## Pre-Req's
The simplest way to get the program started and poke around is to leverage vagrant. You will need the following installed on your machine:

- [VirtualBox](https://www.virtualbox.org/wiki/Downloads): For local VM management
- [Vagrant](https://www.vagrantup.com/downloads.html): For creating VM's through scripts.

## Steps
1 From the root folder, type the following on the command line.

```
vagrant up
```

2 SSH into the VM:

```
vagrant ssh
```

3 Setup a gradle Daemon (Optional):

```
touch ~/.gradle/gradle.properties && echo "org.gradle.daemon=true" >> ~/.gradle/gradle.properties
```

4 Build the application. Note that the -Dspring.profile.active=vagrant is required or your build will break due to some issues with VM's writting to the host machine.

```
gradle -Dspring.profiles.active=vagrant build
```

5 Run the application:

```
gradle -Dspring.profiles.active=vagrant bootRun
```

6 Look at the app. Note you will need to use 127.0.0.1 for now rather than localhost.... we will fix this later.

- Open the browser
- 127.0.0.1:8080
