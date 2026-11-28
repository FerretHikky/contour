# Contour 1.1.2

PhoneField hint and error text now use the same inline inset as TextField (`--rf-text-field-size-md-padding-inline`), so a phone error lines up with the name field error instead of starting at the field edge. The rule is scoped to a TextField group that contains a PhoneField; ordinary TextField geometry is unchanged. A browser regression checks the inset against TextField.

Consumer adoption remains through an immutable release and reviewed update PR.
