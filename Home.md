# Wiki `modern-cpp-font-lock`

## Customization

## Example: Enable font-lock for more operators

By default, operators are no font locked (to avoid the _christmas tree_ effect). However, you could argue they can be overloaded and it could make sense to highlight all/some of them. It is a perfect example to show you how to customize this minor-mode:

With `c++-mode` and `modern-c++-font-lock-mode` enabled, you will see by default:

<p align="center"><img src="https://raw.githubusercontent.com/ludwigpacifici/modern-cpp-font-lock/master/img/all-operator-off-sample.png"/></p>

Add `(add-to-list 'modern-c++-operators "=")` in your init file to enable extra font locking for operators. Now, `=` is highlighted:

<p align="center"><img src="https://raw.githubusercontent.com/ludwigpacifici/modern-cpp-font-lock/master/img/all-operator-on-sample.png"/></p>

## Example: Disable font-lock for attributes

You do not like some part of the font-locking? Fair enough. Let's disable the syntax highlighting for C++ attributes.

With `c++-mode` and `modern-c++-font-lock-mode` enabled, you will see by default:

<p align="center"><img src="https://raw.githubusercontent.com/ludwigpacifici/modern-cpp-font-lock/master/img/attributes-on.png"/></p>

Add `(setq modern-c++-attributes nil)` in your init file to disable font locking for C++ attributes. Now, `[[maybe_unused]]` is no more highlighted:

<p align="center"><img src="https://raw.githubusercontent.com/ludwigpacifici/modern-cpp-font-lock/master/img/attributes-off.png"/></p>

## Known issues

### Correct string literals display

With `modern-c++-literal-string` set to `t`, string literals will be displayed correctly with `cc-mode >= 5.33`.