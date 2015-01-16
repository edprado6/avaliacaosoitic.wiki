### 1. Relacionamento um para muitos

Como se apresentar na view

Dropdown usando Helper Asp .Net MVC

> `@Html.DropDownListFor(model => model.Autor.autor_id, (SelectList)ViewBag.Autores, "Selecione um autor")`

***

**Na classe domínio Autor**

O campo autor_id é chave estrangeira em Livro

// Um autor possui muitos livros.

> `public ICollection<Livro> Livros { get; set; }`

***

**Na classe domínio Livro**

// Todo livro possui um autor

> `[Display(Name = "Autor")]`

> `[Required(ErrorMessage = "Selecione um autor.")]`

> `public Autor Autor { get; set; }`

> `public virtual ICollection<Autor> Autores { get; set; }`
