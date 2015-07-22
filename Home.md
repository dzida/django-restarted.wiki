Welcome to the django-restarted wiki!

Main goals:
1. flexibility, it should be easy to modify or replace any behavior
2. simplicty - avoid magic and hackery

Ideas:
1. separate resources from verbs
2. automatic urls building based on supported verbs
3. nested resources
4. formatters should be optional (probably), any attempt to build json provider should consider underscore -> camelCase mapping
5. content negotiation with Accept header (overridable)
6. reasonable default for error codes (overridable)
7.
