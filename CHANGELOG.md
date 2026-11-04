# v1.1.2
## 11/04/2026

1. [](#bugfix)
    * The skeleton shipped a `config/security.yaml` holding a generated `salt`, so every site installed from it started with the same private key. It's removed, and Grav generates a key of its own for each site on install

# v1.1.1
## 10/24/2026

1. [](#improved)
    * Updated for **Grav 2**: the package now includes Admin2 and installs the released version of every plugin and theme
1. [](#bugfix)
    * Fixed the package build so it attaches to the right release and no longer makes a Grav 1 admin package
    * Created missing `accounts` folder

# v1.1.0
## 18/11/2015

1. [](#new)
    * Printing layout
    
# v1.0.0
## 10/05/2015

1. [](#new)
    * ChangeLog started...
