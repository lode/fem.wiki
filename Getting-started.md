Fem comes with a pre-setup example project.

1. Copy the `example-project/` directory to your own project.
2. Check the `example-composer.json` and use from it what you want.
   It helps you set up your own project's namespace.
3. Change the namespace calls to your own project's name in:
   - `composer.json`
   - `application/bootstrap.php`
   - `application/routing.php`
   - `application/controllers/home.php`
4. Set up a virtual host, i.e. to `dev.projectname`.
5. Navigate to dev.projectname
6. Experiment with `application/controllers/home.php`.
