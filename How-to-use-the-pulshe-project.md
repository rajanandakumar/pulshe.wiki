# Usage :

This project has two parts :

1. Generation of trainings

2. Web server to serve the trainings

   ## Generation of trainings

1. Download the SHE and Totara spreadsheets (if newly available) to a specified location. This is /data/pulshe/she in the web interface machine. This is done by scp (or some version of it)

2. clone the repository
   ```git clone https://github.com/rajanandakumar/pulshe.git```
     (Already available at /data/pulshe/pulshe on the web machine)

3. mkdir training (available but preferred to delete / move and re-create the directory)

3. Fix get_files.py as needed (currently points to /data/pulshe/she)

4. Run the code : ./generateTrainings.sh

5. Move the generated trainings and organogram to final place. For example

   ```
   rm -r /data/pulshe/trainings/ppd
   cp -r trainings /data/pulshe/trainings/ppd
   cp ppd_organogram.json /data/pulshe/prod/ppd/
   ```

Note :

1. On the web interface machine, only points 1, 4, 5 above are needed to generate / update the trainings.
2. After the point 5, we should have a new / updated set of trainings in the final location : /data/pulshe/trainings/ppd



## Web interface

This has two parts

1. Web interface for login to perform the authentication. This is handled by apache, configured and managed using puppet by Chris
   * Some automatic redirection is done
   * Serves the query on successful authentication to mod_wsgi
2. mod_wsgi + flask to perform the authorisation (using the authentication + organogram) and serve the web pages as needed.
   * If a user is not a manager, serve the user's page directly
   * If the user is a manager, serve (using a jinja template) a list of links to the user and the employees directly below the user. Each link will lead to the trainings of the given user / employee / staff member
   * The code for this is committed to github and is available under
     * pulshe/prod (for the production endpoint)
     * pulshe/dev (for the dev endpoint - some extra features in the flask + jinja template modules)

