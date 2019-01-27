# How it works
When user define schema in SDL language, we get most of needed output types and should create some new and extend some existing:
*Extend*:
* Query type (read methods)
* Mutation type (create, update, delete methods)
* Update arguments for fields of certain scalar types 
*Create*
* Connection types
* Input types

Also we should generate resolvers. Resolvers may be separated in two logical parts: 
* transform user input to MongoDB methods 
* and transform execution result back to user.

To split code between directives and attachable modules we use custom properties on fields and types. For example: mmTransform, mmTransformToInput, etc.

So, the most interesting and important steps are:
1. Create input types
2. Transform user input to MongoDB methods
3. Return execution result to user

Let's dive inside.

## Create input types
### Input Kinds
Input types are managed by same name class. It contains common Input Kinds, like Create, Where, WhereUnique. During initialization each module may register Input Kinds. (For example relation directive registers it's own create and update Kinds).
Input Kind is a function of type `({name, initialType, kind }) => GraphQLInput...Type`  which transforms user defined output type to new input type.
### Transform to input
Input Kind may define type with static amount of fields, which differs only by type. But usually (all common kinds) it is mapping of Initial type's fields. Here the first custom property takes place. If field contains function at mmTransformToInput[KIND], then it will be applied during mapping, otherwise default function from InputKinds class will be taken.
TransformToInput function is of type `({ field, kind }) => [FIELD]`

## Transform user input
There are two custom field properties where transformation may be defined.
1. mmTransform
2. mmTransformInput[KIND]

### mmTransform
This property contains function which will be applied for each field where user input exists. It receives Params object as input and return transformed object. Argument is always object with one key, which equals field name.

For example for GraphQL type
```graphql
input AdressInput{
	house: String
	street: String
}
```
and input
```json
{
	"house": "19",
	"street": "Backer street"
}
```

`mmTransform` function for `house` field will be called with argument:
```json
{
	"house":"19"
}
```

This approach allows to transform both the value and the name.

There are several functions which help working with mmTransform:
* `applyInputTransform` -- executes mmTransform for each field. If field is object and does not contain mmTransform, then executes transform for subfields.
* `reduceTransforms` -- executes each function from array with result of previous function as argument. All common transformations defined at [/src/inputTypes/transforms.js](/vitramir/apollo-model-mongodb/src/inputTypes/transforms.js) and may be useful in your code.

### mmTransformInput[KIND]
Most common types use `reduceTransforms` to define mmTransform and  `fieldInputTransform` as first transformation.  This transformation tries to call `mmTransformInput[KIND]` if it exists.
You may use this property if you want to add before middleware to existing transformations. For example `@db` directive.

## Return execution result to user
Natively supported by Apollo field's property `resolve` and directiveResolvers are used. In most cases there is no need to transform data from DB, but some directives use this option:
* @db
* @relation
* @extRelation

## Extend Query and Mutation
[Life cycle](./life-cycle/)

## Update arguments
Arguments are updated during initFields step of [life cycle](./life-cycle/)