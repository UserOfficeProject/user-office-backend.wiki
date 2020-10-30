## Add new Enum to the DataType
Find the DataType enum and add your new DataType. For this example we will call our DataType INTERVAL
```
export enum DataType {
  BOOLEAN = 'BOOLEAN',
  DATE = 'DATE',
  EMBELLISHMENT = 'EMBELLISHMENT',
...
  INTERVAL = 'INTERVAL',
}
```


## Create new file for the component
Create new file under src/models/questionTypes e.g. IntervalDefinition.tsss
In the file create a definition for your new question type, it should contain an object conforming to the interface QuestionRegistry::Question
```
export const IntervalDefinition: Question = {
  dataType: DataType.INTERVAL,
  isReadOnly: false,
  defaultAnswer: {min:0, max:0, units:null},
  validate: (field: QuestionTemplateRelation, value: any) => {
    ...
  },
  createBlankConfig: (): FileUploadConfig => {
  ...
  },
};

```

for information on what does each field do, read below

Then remember to add new definition to the registry. Add new entry to the registry array in src/models/questionTypes/QuestionRegistry.ts
```
const registry = [
  booleanDefinition,
  dateDefinition,
  embellishmentDefinition,
...
  intervalDefinition,
];

```
## Add new data type in the database
Create new SQL database patch in db_patches
```
DO
$$
BEGIN
	IF register_patch('AddIntervalDataType.sql', 'firstnamelastname', 'Adding new question type', 'xxxx-xx-xx') THEN
	BEGIN

    INSERT INTO question_datatypes VALUES('INTERVAL');

    END;
	END IF;
END;
$$
LANGUAGE plpgsql;
```


## Add new FieldConfig
Add new type in src/resolvers/types/FieldConfig.ts e.g. IntervalConfig

add this config to the FieldConfig GraphQL UnionType