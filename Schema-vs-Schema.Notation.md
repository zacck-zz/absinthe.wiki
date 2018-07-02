# Schema Notation Module's Job

1) Macros like `serialize, scalar, etc` build the Flat Stack
2) Absinthe.Blueprint.Schema.build turns the flat stack into a actual blueprint tree
3) Puts the blueprint tree in `__absinthe_blueprint__`.
4) Place any functions into some `__absinthe_` function (ie `__absinthe_serialize__`)

# Schema Module's Job

0) Do everything the Schema Notation Module
1) Take the root schema blueprint and run it through the schema building pipeline
2) The schema building pipeline needs to build something that can return regular `Absinthe.Type` structs
