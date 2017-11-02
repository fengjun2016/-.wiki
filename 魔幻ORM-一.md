``
`<?php`

`class orm`
`{`
	`public $sql = array(`
		`"select" => "select",`
		`"from"   => "from"`
	`);`

	`public function select()`
	`{`
		`$fields = func_get_args();`
		`foreach ($fields as $field) {`
			`if (trim($this->sql[__FUNCTION__] != "select"))`
				`$this->sql[__FUNCTION__] .= ",";`
			`$this->sql[__FUNCTION__] .= $field;`
		`}`
		`return $this;`
	`}`

	`public function where()`
	`{`

	`}`

	`public function from($tableName)`
	`{`
		`$this->sql[__FUNCTION__] .= $tableName;`
		`return $this;`
	`}`

	`public function __toString()`
	`{`
		`return implode(array_values($this->sql), '  ');`
	`}`
`}`

`$orm = new orm();`
`echo $orm->select("uid", "uname", "uage")->from("users")->select("upwd")->select("usex");`
