After pulling down the latest updates via git, follow these steps to properly finish the upgrade:

1. Stop DockerBox  
   `dockerbox down`
2. Update PHP dependencies (if the `composer.lock` file was modified)  
   `composer update`
3. Build containers (will use cached images wherever possible)  
   `dockerbox compose build`
4. Start up the system  
   `dockerbox up`