To include a new distribution you should create a new namespace (PRS-0) with Game Version and Distribuition (aka "rev")  inside [DIST directory](https://github.com/L2jBrasil/L2JPHP/tree/master/src/L2jBrasil/L2JPHP/Models/Dist/) `/src/L2jBrasil/L2JPHP/Models/Dist/`, or use one of that already exist:

For Example:

Interlude/L2JGrundor


With the directory namespace created you can start implementing the Modules based on its interface, lets call it the model set:

* Players
  * Characters
  * Account
  * Inventory
  * Wharehouse
* Clan
  * ClanData
  * Ally
* NPC
  * RaidBoss
  * GrandBoss
  * NPC
  * DropList

Look at this commented implementation of the model `Castle` from the Lucera Classic distribution:

We have this interface:

```php

namespace L2jBrasil\L2JPHP\Models\Interfaces\Residences;

interface Castles
{
    public function all(); //Defined by L2jBrasil\L2JPHP\Models\AbstractBaseModel; 

    public function get($id); //Defined by L2jBrasil\L2JPHP\Models\AbstractBaseModel; 

    public function update($id, $data); //Defined by L2jBrasil\L2JPHP\Models\AbstractBaseModel; 

    public function status($castleId); //Should be implemented

    public function siege(); //Should be implemented

    public function siegeParticipants($castleId); //Should be implemented;

}
```

You may found that almost all revs are derived from l2jserver, with one or other particularity, so you can just extend it from the L2JServer. In case of 100% of compatibility you can just extend it from the base class of the L2jServer modelset.

```php
<?php
namespace L2jBrasil\L2JPHP\Models\Dist\Classic\Lucera\Residences; //Namespace is required and should correspond to the filesystem path


/**
All classes should extend from AbstractBaseModel, this class has the database abstraction and the common methods of:
 get/insert/delete/update/all (support to filters) that is the basis for almost all methods.
**/
use L2jBrasil\L2JPHP\Models\AbstractBaseModel; 

/**
You may use other models, it's very important to use the same model from the same distribution to maintain the compatibility.
**/
use L2jBrasil\L2JPHP\Models\Dist\Classic\Lucera\Players\Characters;

/**
The Class Castle should implement the Interface Castles
**/
class Castles extends AbstractBaseModel implements  \L2jBrasil\L2JPHP\Models\Interfaces\Residences\Castles
{

    protected $_table = 'castle'; //You must define the "main" table of the model, in this case, we use the castle as the base table.
    protected $_primary = 'id'; //And we should know the primary id used to delete, get, and update methods.
/**
The $_tableMap variable is responsible for delivery objects with a standard name, every rev implements its own column name that makes a mess for developers and doesn't allow that panels and website get full compatibility with all revs.
**/
    protected $_tableMap = [
//        "name" => "name", //You should not define names that already follow the standard name
        "tax" => "tax_percent", //For our standard, the colmun name standard is tax, but lucera implement it as tax_percent, so we need to map.
        "vault" => "treasury", //Same for treasury, we call it vault.
    ];


    public function status($castleId)
    {
        //Even if you do not have how to implement the method it should be declared, or will trigger a  fatal error 
        // TODO: Implement status() method. 
    }

    public function siege()
    {

/**
This project implements a query builder developed by me, that makes it compatible with MySQL and SQLServer.
**/
        return $this->select(["castle.id",
				"castle.name as castle",
				"from_unixtime(castle.siege_date/1000) as siege_date", //L2JServer users timestamp instead unixtime, so you must compatibilize
				"castle.tax_percent AS tax", //Inside the model you have the control, you can translate it to avoid extra load to the translator method.
				"leader.char_name leader",
				"clan_pledge.name as clan_name",
				"ally.ally_name"], $this->getTableName())
            ->joinLeft("clan_data as clan", "clan.hasCastle = castle.id")
            ->joinLeft("clan_subpledges as clan_pledge","clan_pledge.clan_id = clan.clan_id and clan_pledge.type = 0")
            ->joinLeft("ally_data as ally","clan.ally_id = ally.ally_id")
            ->joinLeft("characters as leader","leader.obj_Id = clan_pledge.leader_id")
            ->query()
            ->FetchAll();



    }

/**
Here you can compare the SQL structure to the SQL Builder
**/
    public function siegeParticipants($castleId)
    {
        /**
         *
        SELECT
        siege_clans.type,
        clan_pledge.name as clan_name
        FROM siege_clans
        left join clan_data as clan on clan.clan_id = siege_clans.clan_id
        left join clan_subpledges as clan_pledge on clan_pledge.clan_id = clan.clan_id and clan_pledge.type = 0
        WHERE
        siege_clans.residence_id = 4;
         */

        return $this->select(["siege_clans.type",
            "clan_pledge.name as clan_name"], "siege_clans")
            ->joinLeft("clan_data as clan", "clan.clan_id = siege_clans.clan_id")
            ->joinLeft("clan_subpledges as clan_pledge","clan_pledge.clan_id = clan.clan_id and clan_subpledges.type = 0")
            ->where("siege_clans.residence_id = {$castleId}")
            ->query()
            ->FetchAll();
    }
}
```

One of the methods that were not covered in Castle classes is the interaction of insert or update. A good example of that is the Accounts class:


```php
<?php
/**
 * Copyright (C) 2018 L2JBrasil
 * @autor Leonan Carvalho
 * @license MIT
 */

namespace L2jBrasil\L2JPHP\Models\Dist\Interlude\L2JSERVER\Players;


use L2jBrasil\L2JPHP\Models\AbstractBaseModel;
use L2jBrasil\L2JPHP\Models\Dist\Interlude\L2JSERVER\Players\Characters as DefaultCharacters; //Use a alias is good pratice to avoid name colisions

class Accounts extends AbstractBaseModel implements \L2jBrasil\L2JPHP\Models\Interfaces\Players\Accounts
{

    protected $_table = 'accounts';
    protected $_primary = 'login';

    protected $_passencodemethod = "pack";


    protected $_tableMap = [ //L2jServer is our base for model names, so the variable $_tableMap is always empty (array)
    /*    "login" => "login",
        "password" => "password",
        "lastactive" => "lastactive",
        "access_level" => "access_level",
        "lastIP" => "lastIP",
        "lastServer" => "lastServer" */
    ];


   //Ban is l2jserver is a simple access level change, but you may need to call other API or telnet to "kick" the player.
    public function ban($id)
    {
        return $this->update($id, [
            "access_level" => -1
        ]);
    }

    /**
     *
     * @param $login
     * @param $password
     * @return mixed
     *
     *
     */
    public function login($login, $password)
    {
        $login = $this->quote($login); //Its very important to quote correctly the inputs from public forms to avoid injections.
        $pass1 = $this->quote($this->encodepwd($password)); //We will talke about this in sequency


        $loginCol = $this->translate("login"); //In l2jServer you do not need to translate, but, just to example it was used.
        $passwordCol = $this->translate("password");

        $account = $this->select("*")
            ->where("{$loginCol} = {$login}  AND {$passwordCol} = {$pass1} ")
            ->query()
            ->Fetch();

        $success = $account != null;


        //if success we will log the IP address
        if ($success) {
            $this->update($login, [
                $this->translate("lastIP") => $_SERVER['REMOTE_ADDR']
            ]);
        }

        return $success;
    }

/*
The function register will use 2 default fields, $login, and $password all extra fields should be implemented in $data array as $key=>$value format
*/

    public function register($login, $password, $data = [])
    {
        if (!$this->exists($this->translate("login"), $login)) {
            $insertData = [
                $this->translate("login") => $login, //The column should be translated
                $this->translate("password") => $this->encodepwd($password),
            ];

            //Manipulate extra fields, eg email
            if (count($data) > 0) {
                foreach ($data as $col => $value) {
                    $insertData[$this->translate($col)] = $value; //all columns should be translated.
                }
            }

            $this->insert($insertData);

            return $this->get($login);
        }
        return false;
    }

    public function getCharacters($login)
    {
        $CharactersModel = new DefaultCharacters(parent::getConfigSet());

        $accountCol = $CharactersModel->translate("account_name");
        $accountName = $CharactersModel->quote($login);
        
        //The method translateDataObj will translated an array of object recursively, changing any column name to the normalized format
        $Characters = $CharactersModel->translateDataObj( 
            $CharactersModel->select("
                        characters.* , 
                        clanData.clan_name, clanData.clan_level, clanData.ally_name, 
                        S1.class_id AS subclass1,
                        S2.class_id AS subclass2,
                        S3.class_id AS subclass3 
			", $CharactersModel->getTableName(), "characters")
                ->join("clan_data as clanData", "characters.clan_id = clanData.clan_id", "left") //TODO: Normalize
                ->join("character_subclasses AS S1", "S1.char_obj_id = characters.obj_Id AND S1.class_index = '1'", "left") //TODO: Normalize
                ->join("character_subclasses AS S2", "S1.char_obj_id = characters.obj_Id AND S1.class_index = '2'", "left") //TODO: Normalize
                ->join("character_subclasses AS S3", "S1.char_obj_id = characters.obj_Id AND S1.class_index = '3'", "left") //TODO: Normalize
                ->where("{$accountCol} = {$accountName}")
                ->query()
                ->FetchAll()
            , true); //To translated from database, a second parameter should be used as true.
    }
}
```

In this class have 3 main core methods:

The `encodepwd` , `translate` , `translateDataObj` 

- [encodepwd](https://github.com/L2jBrasil/L2JPHP/blob/master/src/L2jBrasil/L2JPHP/Models/AbstractBaseModel.php#L242)  will implement the PWD encrypt as described in the protected variable $_passencodemethod , for example, for Lucera we use the method  "whirlpool" and L2JServer is "pack"
- [translate](https://github.com/L2jBrasil/L2JPHP/blob/master/src/L2jBrasil/L2JPHP/Models/AbstractBaseModel.php#L127) will translate a string to correspondence in the map, if you pass the second parameter is true, will return inverse. From a select (database->model) you should use true, for the opposite (model-> database) you should use false (default)
- [translateDataObj](https://github.com/L2jBrasil/L2JPHP/blob/master/src/L2jBrasil/L2JPHP/Models/AbstractBaseModel.php#L161) the same as translate but for an array of objects.



If you have any question just open a issue :)