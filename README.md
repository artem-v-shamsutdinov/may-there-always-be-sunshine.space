# May There Always Be Sunshine

This repository made some forward-projected predeterministic assumptions and it's notes made a mirror projection, thus solidifying the pattern.  To avoid (potentially very) negative effects of predeterminism, its limitations and most importantly the potential [grave consequences](https://youtu.be/VaVcWScGQjo?si=sN61YNxnCSwG-SES&t=294) associated with it - this repository, the repository of it's notes and the linked version of the PTWE repository will be made private on 27/11/27.  Access requests will be fulfilled annually via [this thread](https://github.com/artem-v-shamsutdinov/past-the-war.earth_unlinked/issues/1).

## Deploying locally

1. If not installed, install [Git](https://git-scm.com/install/)

2. If not installed, install a local web server (for example, install [Node.js](https://nodejs.org/en/download))

3. From a command line terminal navigate to a directory where you would like to place the projects and run:

git clone https://github.com/artem-v-shamsutdinov/past-the-war.earth

git clone https://github.com/artem-v-shamsutdinov/may-there-always-be-sunshine.space

git clone https://github.com/artem-v-shamsutdinov/notes

4. From a command line terminal in the same directory run

cp ./notes/listing/index.html .

If you running cmd.exe on Windows instead of 'cp' run:

copy notes\listing\index.html .

5. Start the local web server from the same directory (for example if you installed Node.js from the command line terminal in the same directory run:

npx http-server

)

6. Navigate in your web browser to localhost port where the index page is running (for example with http-server it should be at http://localhost:8080  If nothing is running on port 8080 check the command line terminal output it should be saing:)

Available on:
  http://127.0.0.1:8080

the displayed port could be different
)
