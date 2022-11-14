# Advanced relations usage

This page shows how relations works internally and also advanced usage.

## Overview

Relation system use interface [`Bdf\Prime\Relations\RelationInterface`](../blob/2.1/src/Relations/RelationInterface.php) for implements relation behaviors.
It provides :
- Create a query for search through related entities of a given entry
- Load and hydrate related entities
- Adding join clauses when perform search query through relation
- Creation and deletion of related entities

> Note: some features are not implemented by all relations types

To get access to the `RelationInterface` instance, call [`RepositoryInterface::relation(string $name)`](../blob/2.1/src/Repository/RepositoryInterface.php#L121).
A more friendly API is also available using [`Bdf\Prime\Relations\EntityRelation`](../blob/2.1/src/Repository/EntityRepository.php) which wrap owner entity and relation.
This object is accessible using [`EntityRepository::onRelation(string $name, object $entity)`](../blob/2.1/src/Repository/EntityRepository.php#L383) 
or [`Model::relation($name)`](../blob/2.1/src/Entity/Model.php#L263) if active record is enabled.

## Usage

See [Declaring relations](./Mapper#declaring-relations) for usage of `RelationBuilder` on `Mapper` class.

### Relations cheat sheet

- **FK** : Foreign key
- **PK** : Primary key

|                  | Current entity has FK as field | FK is the PK of the current entity | Relation to multiple types using a discriminator field |
|------------------|--------------------------------|------------------------------------|--------------------------------------------------------|
| One to one       | `belongsTo`                    | `hasOne`                           | `morphTo`                                              |
| One to many      | N/A                            | `hasMany`                          | N/A                                                    |
| Many to many     | `belongsToMany`                | N/A                                | Good luck                                              |
| I don't know yet | `inherit`                      | N/A                                | `inherit`                                              |

### EntityRelation

`EntityRelation` is a facade object for perform CRUD operations on a relation. 
Method calls will be forwarded to a `Query` instance, so all query's methods can be called directly from this instance to perform search.

API:

| Method name  | Description                                                                                                                                                                                                                  | Supported relation types                | Perform write operation                                                                                                               |
|--------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| `associate`  | Set the foreign key value into the owner entity. With `morphTo` relation, the discriminator field will also be set. Note: the related entity must already have its relation key generated, this method will not generate it. | `belongsTo`, `belongsToMany`, `morphTo` | Only for `belongsToMany` (write into join table)                                                                                      |
| `dissociate` | Set the foreign key field of owner entity to null. With `morphTo` relation, the discriminator field will also be set to null.                                                                                                | `belongsTo`, `belongsToMany`, `morphTo` | Only for `belongsToMany` (delete from join table)                                                                                     |
| `create`     | Instantiate related entity with given fields and set foreign key value on the related entity.                                                                                                                                | `hasOne`, `hasMany`, `belongsToMany`    | Only for `belongsToMany` (save related entity and join table record)                                                                  |
| `add`        | Set foreign key value on related entity and save it to database.                                                                                                                                                             | `hasOne`, `hasMany`, `belongsToMany`    | Yes. On `belongsToMany` this method is equivalent of calling `associate` (i.e. do not save related entity but only join table record) |
| `has`        | Check if the owner has a distant entity relation. i.e. check if record (ownerId, relatedId) exists in join table.                                                                                                            | `belongsToMany`                         | No                                                                                                                                    |
| `attach`     | Same as `add` or `associate`.                                                                                                                                                                                                | `belongsToMany`                         | Yes                                                                                                                                   |
| `detach`     | Same as `dissociate`.                                                                                                                                                                                                        | `belongsToMany`                         | Yes                                                                                                                                   |
| `query`      | Get a `Query` instance of the relation repository, with foreign key and constraints applied.                                                                                                                                 | All                                     | No                                                                                                                                    |
| `saveAll`    | Iterate through attached entities, set foreign key value and save it to database. Note: do not works with detached relation.                                                                                                 | All                                     | Yes                                                                                                                                   |
| `deleteAll`  | Iterate through attached entities and delete all from database. Note: do not works with detached relation.                                                                                                                   | All                                     | Yes                                                                                                                                   |
| `isLoaded`   | Check if relation is already loaded on the owner entity. Note: do not works with detached relation.                                                                                                                          | All                                     | No                                                                                                                                    |

Example:

```php
<?php

use Bdf\Prime\Query\Expression\Like;

// Get owner entity
$user = User::findById($uid);

// Get RelationEntity instance
$relation = $user->relation('groups');

// Get all groups of the user
// Will execute query: "SELECT * FROM groups t0 INNER JOIN user_group t1 ON t1.groupId = t0.id WHERE t1.userId = {$user->id()}"
$relation->all();

// Use query methods to apply filters on query
// Will execute query: "SELECT * FROM groups t0 INNER JOIN user_group t1 ON t1.groupId = t0.id WHERE t1.userId = {$user->id()} AND t0.name LIKE 'Foo%'"
$relation->where('name', (new Like('Foo'))->startsWith())->first();

$newGroup = Group::findById($gid);

if ($relation->has($newGroup)) {
    // Link given group to user
    // In case of belongsToMany, this method will insert relation entity into the join table
    // On other relations, this method will set the foreign key value on the related entity, and save the related entity by calling `RepositoryInterface::save()`
    $relation->add($newGroup);
}

// Set the "admin" field to $user->id() and save it to database
$user->relation('administrated')->add(new Group(...));
```

### Loading relations

> Note: this section is not available for detached relations

Relations API can be used to load relations tree into entities attributes. There are three way for loading relations :
- Using `Query::with(string|array $relations)` : relations will be loaded on each entity returned by query.
- Using *eager* mode on relation declaration using `RelationBuilder::mode(RelationBuilder::MODE_EAGER)` : relation will be automatically loaded once owner has been retrieved from database. This is equivalent of calling `Query::with()` on every query.
- Using [`Model::load(string|array $relations)`](../blob/2.1/src/Entity/Model.php#L233) : load relations on the given entity.

The `$relations` follow the format :
- an array of string which represent path of deep relations name to load, separated by `.`. ex: `$user->load('groups.admin.administrated')` loads all groups, with all there admin users, with all administrated groups.
- an associative array, with relation name as key, and array of filters as value. ex: `$user->load(['groups' => ['admin.name' => 'John'])` loads all groups administrated by "John".
- a recursive associative array structure with relation name as key, a value as array with key `constraints` which store filters to apply, and `relations` which define sub-relations recursively.
  ex: `$user->load(['groups' => ['contraints' => ['admin.name' => 'John'], 'relations' => ['admin']]])` loads all groups administrated by "John", with admin of each group.

To disable eager loading on a given query you can call `Query::without(array|string $relations)`.

> Note: It's advisable to use `Query::with(string|array $relations)` or eager relations if you want to load relations of a bunch of entities.
> Those methods will execute a minimal number of query (1 query on most relations types, 2 on `belongsToMany`) 
> whereas calling `Model::load()` will execute a query on each owner entity (N+1 problem).

All those methods will call internally [`RelationInterface::load()`](../blob/2.1/src/Relations/RelationInterface.php#L87) or [`RelationInterface::loadIfNotLoaded()`](../blob/2.1/src/Relations/RelationInterface.php#L117), which will perform a select query.

> By default, `Model::load()` will not execute a query and refresh relation entities if already loaded. To force reload of relation, use `Model::load()`.

Example:

```php
<?php

$user = $this->session()->user();
$user->load(['groups.admin', 'credentials']); // Load all groups with related admin, and also credentials

// When loading a list of entities, perform use with()
foreach (Groups::with('admin')->walk() as $group) {
    $group->admin(); // admin is loaded here 
} 
```

### Filtering using relations

Fields of relations (and sub-relations) can be used as query filter. When a relation is detected on a filter, `RelationInterface::join()` will be called, 
and automatically apply `Query::joinEntity()` clause.

Example:

```php
<?php

// Get all users which are member of groups administrated by "John"
// The executed query will be :
// SELECT * FROM users t0                         -- Base query
// INNER JOIN user_group t1 ON t1.userId = t0.id  -- "groups" relations use a join table, so first add join on the join table
// INNER JOIN groups t2 ON t1.groupId = t2.id     -- add join on the actual groups table
// INNER JOIN users t3 ON t2.admin = t3.id        -- add join for the "admin" relation of "groups"
// WHERE t3.name = 'John'                         -- now filter is added
User::where('groups.admin', 'John')->all();
```

### BelongsTo

BelongsTo permit to create a relation with a single entity when foreign key is stored as field on the current entity. 
The foreign key can be stored into an embedded entity to ensure that relation entity and foreign key value are always synchronized.

Queries :
- `RelationInterface::load()` or `RelationInterface::link()` will execute query `SELECT * FROM [relation_entity] WHERE [relation_pk] = [owner_fk]`.
- `RelationInterface::join()` will add join clause `INNER JOIN [relation_entity] ON [relation_pk] = [owner_fk]`.

Example:

```php
<?php

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;

class User
{
    public ?int $id = null;
    // ...
    
    // Define foreign key
    public ?int $invitationId = null;
    
    // Same but as attached embedded relation
    public ?Invitation $invitation = null;
}

class Invitation
{
    // Primary key
    public ?int $id = null;
    public ?string $key = null;
    public ?int $creatorId = null;
}

class UserMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
            ->integer('invitationId')->alias('invitation_id')->nillable() // Define foreign key as field
            
            ->embedded('invitation', Invitation::class, function (FieldBuilder $builder) {
                $builder->integer('id')->alias('invitation_id')->nillable(); // Define foreign key on embedded field
            })
        ;
    }
    
    public function buildRelations(RelationBuilder $builder): void
    {
        $builder->on('invitation')
            ->belongsTo(Invitation::class, 'invitationId') // Define relation to Invitation using invitationId as foreign key
            ->detached() // invitation entity is not stored, so relation must be detached
        ;

        // Define relation on embedded entity
        $builder->on('invitation')
            ->belongsTo(Invitation::class, 'invitation.id')
        ;
    }
}
```

### HasOne

HasOne permit to create a relation with a single entity when the foreign key is the current entity primary key (i.e. foreign key is stored as field on the relation entity).
Unlike BelongsTo, an embedded entity cannot be used to store relation.

Queries :
- `RelationInterface::load()` or `RelationInterface::link()` will execute query `SELECT * FROM [relation_entity] WHERE [owner_pk] = [relation_fk]`.
- `RelationInterface::join()` will add join clause `INNER JOIN [relation_entity] ON [relation_fk] = [owner_pk]`.

Example:

```php
<?php

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;

class User
{
    public ?int $id = null;
    // ...
    
    // Define relation field (only for attached relation)
    public ?Credentials $credentials = null;
}

class Credentials
{
    public ?int $userId = null; // Relation key
    public ?string $login = null;
    public ?string $password = null;
}

class UserMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
        ;
    }
    
    public function buildRelations(RelationBuilder $builder): void
    {
        // Define relation entity and key using "Class::key" syntax
        $builder->on('credentials')
            ->hasOne(Credentials::class . '::userId')
        ;
    }
}
```

### HasMany

HasMany permit to create a relation with a multiple entity when the foreign key is the current entity primary key (i.e. foreign key is stored as field on the relation entity).
This relation is same as HasOne but on an arbitrary number of related entities instead of single one.

Queries :
- `RelationInterface::load()` or `RelationInterface::link()` will execute query `SELECT * FROM [relation_entity] WHERE [owner_pk] = [relation_fk]`.
- `RelationInterface::join()` will add join clause `INNER JOIN [relation_entity] ON [relation_fk] = [owner_pk]`.

Example:

```php
<?php

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;
use Bdf\Prime\Collection\EntityCollection;

class User
{
    public ?int $id = null;
    // ...
    
    // Define relation field (only for attached relation)
    // Note: because it's a "many" relation, default value is an empty array instead of null
    public array $parameters = [];
    
    // You can also use a custom collection instead of native array
    public ?EntityCollection $parameters = null;
}

class Parameter
{
    public ?int $userId = null; // Relation key
    public ?string $name = null;
    public mixed $value = null;
}

class UserMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
        ;
    }
    
    public function buildRelations(RelationBuilder $builder): void
    {
        // Define relation entity and key using "Class::key" syntax
        $builder->on('parameters')
            ->hasMany(Parameter::class . '::userId')
        ;

        // To use a custom collection, simply call `wrapAs` on relation builder
        $builder->on('parameters')
            ->hasMany(Parameter::class . '::userId')
            ->wrapAs(EntityCollection::class)
        ;
    }
}
```

### BelongsToMany

BelongsToMany permit to create a "many to many" relation with another entity using a join table (i.e. table with two foreign key for perform mapping).
Because it uses a join table, nor current entity or relation entity store the foreign key.

Queries :
- `RelationInterface::load()` will execute two queries :
  - One for loading join table : `SELECT * FROM [join_table] WHERE [owner_pk] = [join_table_fk]`
  - The other for loading actual relation : `SELECT * FROM [relation_table] WHERE [relation_pk] IN ([join_table_fk])`
  - Execute two queries ensure that each relation entities will not be loaded twice even if two owner entities has relation to the same relation entity
- `RelationInterface::link()` will execute query `SELECT * FROM [relation_table] INNER JOIN [join_table] ON [relation_pk] = [join_table_relation_fk] WHERE [owner_pk] = [join_table_owner_fk]`
- `RelationInterface::join()` will add join clauses :
  - On join table `INNER JOIN [join_table] ON [owner_pk] = [join_table_owner_fk]`
  - And then on relation table `INNER JOIN [relation_table] ON [relation_pk] = [join_table_relation_fk]`

Example:

```php
<?php

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;
use Bdf\Prime\Collection\EntityCollection;

class User
{
    public ?int $id = null;
    // ...
    
    // Define relation field (same as HasMany relation)
    public array $groups = [];
}

// Define join table
class UserGroup
{
    // Both keys should be defined as primary key
    public ?int $userId = null; // FK to owner entity
    public ?int $groupId = null; // FK to relation entity
}

class Group
{
    public ?int $id = null; // Primary key
    // ...
}

class UserMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
        ;
    }
    
    public function buildRelations(RelationBuilder $builder): void
    {
        $builder->on('groups')
            ->belongsToMany(Group::class) // Define relation entity
            ->through(UserGroup::class, 'userId', 'groupId') // Define join table with key mapping
        ;
    }
}
```

### MorphTo

MorphTo, like BelongsTo permit to create a relation with a single entity when foreign key is stored as field on the current entity, 
but allow maps to different relation entity types using a discriminator field. 

Queries :
- `RelationInterface::load()` or `RelationInterface::link()` 
  will execute query `SELECT * FROM [relation_entity] WHERE [relation_pk] = [owner_fk] AND [discriminator_field] = [discriminator_value]`.
  Multiple queries may be executed if owners entities has relation to multiple entity types (one query per relation entity type).
- `RelationInterface::join()` will add join clause `INNER JOIN [relation_entity] ON [relation_pk] = [owner_fk]` and also where clause `AND [discriminator_field] = [discriminator_value]`.

> Note: To perform join operation (i.e. on search), you need to explicitly set the discriminator value on the filter name after "#" character.
> Ex: If uploader is polymorphic, to search all uploads from user named John, use : `Upload::where('uploader#user.name', 'John')->all()`

Example:

```php
<?php

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;

class Upload
{
    public const UPLOADER_TYPE_USER = 'user';
    public const UPLOADER_TYPE_ADMIN = 'admin';

    public ?int $id = null;
    // ...
    
    // Define foreign key
    public ?int $uploaderId = null;
    // Define discriminator field
    public ?string $uploaderType = null;
    
    // Define relation field (only on attached relation)
    // Note: because relation is polymorphic, it can have multiple types
    public User|Admin|null $uploader = null;
}

class User
{
    public ?int $id = null;
    // ...
}

class Admin
{
    public ?int $id = null;
    // ...
}

class UploadMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
            ->integer('uploaderId')->alias('uploader_id')->nillable() // Define foreign key as field
            ->string('uploaderType')->alias('uploader_type')->nillable() // Define discriminator field
        ;
    }

    public function buildRelations(RelationBuilder $builder): void
    {
        $builder->on('uploader')
            // Define foreign key and discriminator
            ->morphTo('uploaderId', 'uploaderType', [
                // Map discriminator value to relation entity class
                Uploader::UPLOADER_TYPE_USER => User::class,
                Uploader::UPLOADER_TYPE_ADMIN => Admin::class,
            ])
        ;
    }
}
```

### ByInheritance

ByInheritance permit to define actual relation type and parameters on subclass of the current entity.
Executed queries and behavior are undefined until actual owner type is known.

Like [MorphTo](#morphto), discriminator value must be specified to perform join query.

Example:

```php
<?php

use Bdf\Prime\Mapper\SingleTableInheritanceMapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;

class Upload
{
    public ?int $id = null;
    
    // Define type discriminator
    public string $type;
    
    // Define foreign key
    public ?int $ownerId = null;
    
    // Define relation property
    public mixed $owner = null;
}

// Create sub-entity classes
class Avatar extends Upload
{
    public const TYPE = 'avatar';

    // Define discriminator value
    public string $type = self::TYPE;
}

class ArticleImage extends Upload
{
    public const TYPE = 'article_image';

    // Define discriminator value
    public string $type = self::TYPE;
}

// To use inherit relation, you must extend SingleTableInheritanceMapper
class UploadMapper extends SingleTableInheritanceMapper
{
    // Define the discriminator field
    protected $discriminatorColumn = 'type';
    
    // Define discriminator value mapping
    protected $discriminatorMap = [
        Avatar::TYPE => Avatar::class,
        ArticleImage::TYPE => ArticleImage::class,
    ];

    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
            ->integer('type')
            ->integer('ownerId')->alias('owner_id')->nillable() // Define foreign key
        ;
    }

    public function buildRelations(RelationBuilder $builder): void
    {
        // Declare that "owner" relation will be defined on subclasses
        $builder->on('owner')->inherit('ownerId');
    }
}

// Extends base mapper
class AvatarMapper extends UploadMapper
{   
    public function buildRelations(RelationBuilder $builder): void
    {
        parent::buildRelations($builder);
        
        // Define actual relation
        $builder->on('owner')
            ->belongsTo(User::class, 'ownerId')
        ;
    }
}

class ArticleImageMapper extends UploadMapper
{   
    public function buildRelations(RelationBuilder $builder): void
    {
        parent::buildRelations($builder);
        
        // Define actual relation
        $builder->on('owner')
            ->belongsTo(Article::class, 'ownerId')
        ;
    }
}

// Get all avatar of users with name starting with J
Upload::where('owner#user.name', ':like', 'J%')->all();

// You can also use subclass without specifying discriminator
Avatar::where('owner.name', ':like', 'J%')->all();
```

### Custom relation

If none of the relation types above corresponds to your relation, you can create a custom relation type and 
declare it using `RelationBuilder::custom()`.
A custom relation must be a class that implements [`CustomRelationInterface`](../blob/2.1/src/Relations/CustomRelationInterface.php).

This interface add method `add()` in addition of base `RelationInterface`, which is a factory method used to create the relation instance.

Some utility or base classes are also present to simplify implementation :

#### [`AbstractRelation`](../blob/2.1/src/Relations/AbstractRelation.php)

The base class that should be used for declare relations.
It implements all common operations, like relation hydration / extraction, check if relation is already loaded, additional constraints. 
It also throws `BadMethodCall` on each `RelationInterface` API methods, which allow to implements only necessary methods on relation.

Methods to implements :
- `applyWhereKeys` : Add filters on relation query, used by `RelationInterface::link()` or `RelationInterface::load()`.
- `relationRepository` : Get the repository instance of the relation entity.
- `load` : Perform load of attached entities. `AbstractRelation::query()` can be used on implementation.
- `link` : Create the relation query. `AbstractRelation::query()` can be used on implementation.
- `join` : Add join clauses on query. Use when query has a filter on the relation. `AbstractRelation::applyConstraints()` should be called.
- `joinRepositories` : Repositories used to join the relation entity to register on query.

#### [`ForeignKeyRelation`](../blob/2.1/src/Relations/Util/ForeignKeyRelation.php)

Trait which implements foreign key usage. The class must extends `AbstractRelation`.
It provides `applyWhereKeys` method, and also getter and setters for both local and distant keys.

When used on `AbstractRelation` the implementation must :
- Define `ForeignKeyRelation::localKey` and `ForeignKeyRelation::distantKey` values.
- Other unimplemented methods : `relationRepository`, `load`, `link`, `join`, `joinRepositories`.

#### [`Relation`](../blob/2.1/src/Relations/Relation.php)

The base class for relations using a foreign key. It extends `AbstractRelation` and use trait `ForeignKeyRelation`, and implements `load` method.

Methods to implements :
- `relations` : Execute relation query.
- `match` : Store result of relation query into owner entities.
- `relationRepository` : Get the repository instance of the relation entity.
- `load` : Perform load of attached entities. `AbstractRelation::query()` can be used on implementation.
- `link` : Create the relation query. `AbstractRelation::query()` can be used on implementation.
- `join` : Add join clauses on query. Use when query has a filter on the relation. `AbstractRelation::applyConstraints()` should be called.
- `joinRepositories` : Repositories used to join the relation entity to register on query.

#### [`SimpleTableJoinRelation`](../blob/2.1/src/Relations/Util/SimpleTableJoinRelation.php)

Trait which implements relation with single level of join. The class must extends `AbstractRelation`.
It provides `relationRepository`, `link`, `join`, `joinRepositories` methods.

You must implement method `buildJoinClause` which adds required "JOIN ON" clauses.
When used on a subclass of `Relation`, only write methods of the relation should be implemented.

#### [`EntityKeys`](../blob/2.1/src/Relations/Util/EntityKeys.php)

Implementation of keys set, with hash code and equals.

Example:

One-to-many relation, with foreign keys stored as CSV on a field of the owner entity.

```php
<?php

use Bdf\Prime\Collection\Indexer\EntityIndexerInterface;
use Bdf\Prime\Query\Expression\Attribute;
use Bdf\Prime\Query\JoinClause;
use Bdf\Prime\Query\ReadCommandInterface;
use Bdf\Prime\Relations\AbstractRelation;
use Bdf\Prime\Relations\CustomRelationInterface;
use Bdf\Prime\Relations\RelationInterface;
use Bdf\Prime\Relations\Util\ForeignKeyRelation;
use Bdf\Prime\Relations\Util\SimpleTableJoinRelation;
use Bdf\Prime\Repository\RepositoryInterface;

// Use AbstractRelation because a custom load() method is required
class ArrayForeignKeyRelation extends AbstractRelation implements CustomRelationInterface
{
    use ForeignKeyRelation;
    use SimpleTableJoinRelation {
        link as private baseLink;
    }

    public function __construct($attributeAim, RepositoryInterface $local, string $localKey, RepositoryInterface $distant, string $distantKey)
    {
        parent::__construct($attributeAim, $local, $distant);

        $this->localKey = $localKey;
        $this->distantKey = $distantKey;
    }

    public function link($owner): ReadCommandInterface
    {
        if (!is_array($owner)) {
            return $this->baseLink($owner);
        }

        // Handle link on collection of owners
        return $this->query(array_merge(...$this->getLocalKeyValue($owner)));
    }

    public function load(EntityIndexerInterface $collection, array $with = [], $constraints = [], array $without = []): void
    {
        if ($collection->empty()) {
            return;
        }

        // Get all keys
        $keys = array_merge(...$this->getLocalKeyValue($collection->all()));
        $keys = array_unique($keys);

        // Execute relation query
        $relations = $this->relations($keys, $with, $collection, $without);

        // Hydrate relations
        $this->match($collection->all(), $relations);
    }

    protected function relations($keys, $with, $constraints, $without): array
    {
        return $this->query($keys, $constraints)
            ->by($this->distantKey)
            ->with($with)
            ->without($without)
            ->all()
        ;
    }

    protected function match($collection, $relations): void
    {
        foreach ($collection as $local) {
            $distant = [];

            foreach ($this->getLocalKeyValue($local) as $key) {
                if (isset($relations[$key])) {
                    $distant[] = $relations[$key];
                }
            }

            $this->setRelation($local, $distant);
        }
    }

    protected function buildJoinClause(JoinClause $clause, $query, $alias)
    {
        // Use like condition on join
        $clause->on($alias.'>'.$this->distantKey, ':like', new Attribute("CONCAT('%%,', %s, ',%%')"));
    }

    // Implements write methods for relation

    public function associate($owner, $entity)
    {
        // Set keys and relations values
        $keys = $this->getLocalKeyValue($owner);
        $relations = $this->getRelation($owner);

        $keys[] = $this->getDistantKeyValue($entity);
        $relations[] = $entity;

        $this->setLocalKeyValue($owner, $keys);
        $this->setRelation($owner, $relations);
    }

    public function dissociate($owner)
    {
        // Unset keys and relation values
        $this->setLocalKeyValue($owner, []);
        $this->setRelation($owner, []);
    }

    public function add($owner, $related): int
    {
        // Associate and save
        $count = $this->distant->save($related);
        $this->associate($owner, $related);

        return $count + $this->local->save($owner);
    }

    public function saveAll($owner, array $relations = []): int
    {
        $count = 0;

        // Save all attached relations
        foreach ($this->getRelation($owner) as $entity) {
            $count += $this->distant->saveAll($entity, $relations);
        }

        return $count;
    }

    public function deleteAll($owner, array $relations = []): int
    {
        $count = 0;

        // Save all attached relations
        foreach ($this->getRelation($owner) as $entity) {
            $count += $this->distant->deleteAll($entity, $relations);
        }

        return $count;
    }

    // Factory method
    public static function make(RepositoryInterface $repository, string $relationName, array $relationMeta): RelationInterface
    {
        return new ArrayForeignKeyRelation(
            $relationName,
            $repository,
            $relationMeta['localKey'],
            $repository->repository($relationMeta['entity']), // 'entity' and 'distantKey' options are set by RelationBuiler::entity()
            $relationMeta['distantKey']
        );
    }
}

use Bdf\Prime\Mapper\Mapper;
use Bdf\Prime\Mapper\Builder\FieldBuilder;
use Bdf\Prime\Relations\Builder\RelationBuilder;

class UserMapper extends Mapper
{
    public function buildFields(FieldBuilder $builder): void
    {
        $builder
            ->integer('id')->autoincrement()
            // ...
            ->arrayOfInt('roleIds') // Custom foreign key
          ;
    }
    
    public function buildRelations(RelationBuilder $builder): void
    {
        $builder->on('roles')
            ->custom(ArrayForeignKeyRelation::class)
            ->option('localKey', 'roleIds') // Define localKey parameter
            ->entity(Role::class) // Define distant entity and key
        ;
    }
}
```
