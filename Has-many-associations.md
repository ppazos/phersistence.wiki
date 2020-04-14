Has-many associations are defined in this way:

`class Note extends \phersistent\Phersistent {`

  `public $date_created = self::DATETIME;`
  `public $note = self::TEXT;`
  `public $notes = array(\phersistent\PhSet::class, Note::class);`

  `public $table = 'note';`

  `function init()`
  `{`
    `return array(`
      `'date_created' => date('Y-m-d H:i:s')`
    `);`
  `}`

  `function notes_equality($a, $b) {`
    `return $a->get_note() == $b->get_note();`
  `}`
`}`


The $notes attribute is a has-many declaration from Note to Note (association to self or loop association). The destination type is defined by the second element in the array, that is Note::class. The first element in the array is the class of the has-many container, and that could be one of:

+ \phersistent\PhCollection: container of elements without order, doesn't check for duplicates
+ \phersistent\PhSet: container of elements, checking for duplication
+ \phersistent\PhList: container of elements, with order, doesn't check for duplicates

For the PhSet to avoid adding duplicated elements, an equality function could be defined in the same class. On the example above you can see 'notes_equality', wich starts with the attribute name "notes", followed by "_equality". Using that convention, lets Phersistent to find the equality function and configure the PhSet to use it every time an item is added to the set, and with that, avoids to add duplicated elements.

Note that if no equality function is specified, PhSet will use the "id" equality, checking objects by id, which only works if the objects are already saved in the database (only saved objects have an id).

On the example above, the equality function checks if there are two notes with the same text, to avoid adding the same note twice to a set.