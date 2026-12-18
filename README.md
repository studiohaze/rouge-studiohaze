# Topaz and Lispex for Rouge

A Rouge plugin for [Topaz](https://topaz.ooo/) and [Lispex](https://www.lispex.com/), from STUDIO HAZE. It registers `topaz` for `.tpz` files and `lispex` for `.lspx` files.

The highlighting rules follow the Topaz 5.21 and Lispex 1.21 syntax lines. Syntax highlighting is not language validation or a claim of compatibility with Topaz 6.0 or Lispex 2.0.

## Install

Add it to your Gemfile from this repository.

```ruby
gem 'rouge-studiohaze', git: 'https://github.com/studiohaze/rouge-studiohaze'
```

## Use

```ruby
require 'rouge-studiohaze'
lexer = Rouge::Lexer.find('lispex')
html = Rouge::Formatters::HTML.new.format(lexer.lex('(define x 1/3)'))
```

In Jekyll, require the plugin from a file under `_plugins/`. GitHub Pages runs a restricted build that doesn't load custom plugins, so build the site somewhere that does.

The Topaz lexer handles plain and triple-quoted strings, interpolation, Unicode names and comments. The Lispex lexer handles exact rationals, character literals and nested block comments at any depth.

## Develop

```sh
gem install rouge -v 5.1.0 --no-document
gem build rouge-studiohaze.gemspec
```

## Links

- [Topaz 5.21 documentation](https://topaz.ooo/v5.21/en/docs)
- [Topaz source](https://github.com/studiohaze/topaz)
- [Lispex 1.21 documentation](https://www.lispex.com/v1.21/en/docs)

## License

MIT
