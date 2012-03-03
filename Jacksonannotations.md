# Jackson Annotations

This page lists all general-purpose Jackson 2.0 annotations, grouped by functionality.

For older (Jackson 1.x) annotations, refer to [FasterXML Wiki](http://wiki.fasterxml.com/JacksonAnnotations).

All annotations include a brief explanation, as well as a link to full explanation.

## Property Naming

* JsonProperty (also indicates that property is to be included) is used to indicate external property name, name used in data format (JSON or one of other supported data formats)

## Property Inclusion

* @JsonIgnore: simple annotation to use for ignoring specified properties
* @JsonIgnoreProperties: per-class annotation to list properties to ignore, or to indicate that any unknown properties are to be ignored.
* @JsonIgnoreType: per-class annotation to indicate that all properties of annotated type are to be ignored.
* @JsonInclude: annotation used to define if certain "non-values" (nulls or empty values) should not be included when serializing; can be used on per-property basis as well as default for a class (to be used for all properties of a class)

## Deserialization and Serialization details

* @JsonFormat: general annotation that has per-type behavior; can be used for example to specify format to use when serializing Date/Time values.

## Deserialization details

* @JacksonInject: annotation to indicate that property should get its value via "injection", and not from data (JSON).

## Serialization details

* @JsonGetter: alternative to @JsonProperty, for marking that specified method is a "getter-method"

## Type handling

## Object references, identity

* @JsonManagedReference, @JsonBackReference: pair of annotations used to indicate and handle parent/child relationships expressed with pair of matching properties

## Meta-annotations

* @JacksonAnnotation
* @JacksonAnnotationsInside
