# Life Сycle
## Entry point
`makeExecutablSchema` method defined at [/src/index.js](/vitramir/apollo-model-mongodb/src/index.js) is the entry point. It consists of these steps:
* append AMM typeDefs, resolvers, etc. to user defined values
* append typeDefs, resolvers, etc. from [Modules](./modules)
* build schema using Apollo’s `makeExecutableSchema`
* call `mmOnSchemaBuild` for each type and type’s field
* call  TypesInit
* call FieldsInit
* create connection types for each type with `@model` directive (there is no special utility, because it is the only place where output type is generated)
* extend Query and Mutation