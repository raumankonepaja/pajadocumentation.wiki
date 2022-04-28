# Rest API routes
Every route starts with /api/ and is grouped with a general category for organization purposes. Expect for / which just returns every registered route.

I've not added / to everything but you should so the addresses work. 
Eg. 
/api/tyonumero/ or
/api/tyonumero/state

## Categorys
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
* fileupload
