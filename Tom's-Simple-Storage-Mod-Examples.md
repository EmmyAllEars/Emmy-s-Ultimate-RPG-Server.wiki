# Description

![Pasted image 20220820123255](https://user-images.githubusercontent.com/3710219/192663701-c348a1ae-966f-4d61-a9e2-93eb5d0dc91c.png)

Simple vanilla style storage mod.  
Features:

-   Storage Terminal
-   Inventory Connector
-   Open Crate

> [!WARNING]
> Not actually simple.

# New Items

## Cables

-   can run up to 2048 blocks (need both chunks to be loaded)

-   connect to:
    - each other
    - Proxy
    - Cable Connectors
    - Base Connector
    - Hoppers (mod, not vanilla)

## Terminal (Storage or Crafting)

Attach to Cable Connectors or Base Connector

![2022-08-24_18 00 14](https://user-images.githubusercontent.com/3710219/192663740-812e57db-29b7-468f-aa46-62736593e6d3.png)

## Connecting Two systems

Base Connector → cables → Cable Connector → Proxy → Base Connector

![2022-08-24_18 15 20 1](https://user-images.githubusercontent.com/3710219/192663783-a78dc87c-19e4-41e1-8988-12ee919fb273.png)

## Hoppers (modded, not vanilla)

Can Import and export items from the storage network. Exporting **requires** a filter (used for sorting).


### Exporting Example 
> Networked Chest --> Hopper (Modded, Big End on Chest) --> cables --> Base Connector (target network)

This example creates an export from one system to another. The target network contents are ***not visible*** in primary network. 

![2022-08-24_18 09 37](https://user-images.githubusercontent.com/3710219/192663826-cbaed553-ff76-4ee1-bb4d-d1138479b43f.png)



## Proxy

Vanilla hoppers can connect to rear face of Proxy, but it's better to use modded hoppers to grab items and import to network.

> Vanilla Hopper → Proxy → chest in network/Base Connector


# Project Page

https://modrinth.com/mod/toms-storage