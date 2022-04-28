# Rest API routes
Every route starts with /api/ and is grouped with a general category for organization purposes. Expect for / which just returns every registered route.

I've not added / to everything but you should so the addresses work. 
Eg. 
/api/tyonumero/ or
/api/tyonumero/state

I really should just convert this whole thing to GraphQL...

## Categorys

### HTTP GET
* tyonumero
    * /
      > Returns tyonumero object 
    * state
      > Returns database update state
    * changed/:esilatauksen_idmuutos/:viimeisin_muutos
      > Takes in database states as url params
    * vaiheANDhenkilo
      > Returns currently registered persons and kuormitusryhmät
* tyojono
    * jono/:id
      > Gets tyojono by user id
    * regex/:id
      > Regex search database by tyonumero

### HTTP POST
Set content-type/json header

* tyonumero
    * update
      > Post following in request body  idtyonumero, column, value
      > idtyonumero is just tyonumero to update
      > column is the column we are updating
      > value is the new value
    * post
      > This route is used to add work into workque
      > requst body info, krTunnus, tavoiteaika, varattuaika, tila, krNimi, idhenkilo, idvaihe 
      > These are found in db
    * deletetask
      > request body idtehtava
* tyojono
    * log
      > logs hours
      > request body checkedComponents,userInputOBJ
      > These objects are found in workque modal component
    * done
      > request body doneObjects
      > doneObjects is array of objects which have idNum property



***
# File structure
Most of the routes follow the same kind of structure

Routes folder is the access or registration point which pass the request along to controllers folder which contains the business logic.
Models folder contains SQL statements in functions for easier re-using.
SQL connection is defined in db.js and to use that connection, just import it.



