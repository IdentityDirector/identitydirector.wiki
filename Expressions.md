## Concat Expression
Used to concat string values.
Can be used with a MUSTAPPLY_ switch, if one input is null whole expression returns null. This is useful when building filters for identity pickers or list views which would be invalid if one of the inputs is not present.

```
%EXP_{​​​​​​Binding}​​​​​​ + 'static string' + {​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​..._END%
%EXP_MUSTAPPLY_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​+ 'static string' + {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​..._END%
```

## Equivalence Check Expression
Used to check multiple attributes. Returns a boolean value.If comparing multivalue string attributes, only the first value is compared!
```
%EXP_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='Value' AND {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='Value' OR {​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​!='Value'_END%
```
Boolean Binding Example
```
%EXP_{​​​​​​​​​​​​​​​​​​​​​​​​​​​BooleanBinding}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='true' AND {​​​​​​​​​​​​​​​​​​​​​​​​​​​BooleanBinding2}​​​​​​​​​​​​​​​​​​​​​​​​​​​=='false'_END%
```

## Negation Expression
Used to negate boolean values. (RCDC Visibility Toggles)
```
%EXP_!{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​_END%
```

## Filter Expression
Adds the filter xml pre- and postfix to the variable. This is used for Set and Groupfilters, which have a xml post- and prefix.
```
%FILTER_{​​​​​​​​​​​​​​​​​​​​​​​​​​​Binding}​​​​​​​​​​​​​​​​​​​​​​​​​​​_END%
```