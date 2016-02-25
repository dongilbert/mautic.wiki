# Overview #
We've now added the ability for our developers and users to create their templates in the popular [Twig](http://twig.sensiolabs.org) templating language. The main benefit for this is that it allows us to more easily push towards a template marketplace where users and developers can share templates and layouts amongst the community. 

Once you're ready, go ahead and check out the [Mauve](https://github.com/dongilbert/mautic/tree/feature-templates/themes/Mauve) template provided in the core. This is a former PHP template that has been converted to Twig and supports all of Mautic's features.

## Required Changes ##
The first thing you'll notice about the template changes is that you are now required to have your configuration file in the JSON format, rather than in PHP. You can easily convert this file using the command `php app/console mautic:theme:json-config --theme=<theme name>` from your console.

When updating your theme to Twig, you'll see that overall there are very minor syntax changes.
## Syntax Changes ##

**Extending a layout**

In PHP, you could write `$view->extend('name.of.layout.to.extend.php')` anywhere in your view layout and the system would recognize that you are extending another layout, and render appropriately. In a Twig template, you _must_ declare that you are extending another layout on the very first line of your layout file.
```twig
{% extends ":Mauve:base.html.twig" %}
```

**Rendering a Slot**

To render a slot in PHP, you would access the `SlotsHelper` class via the view object, like so. 
```php
$view['slots']->output('pageTitle', 'default content');
```
When writing a Twig template, you would simply change the way you access the `SlotsHelper`.
```twig
{{ slot('pageTitle', 'default content') }}
```
Pretty easy, right? So any place where you want to render a slot, you just use that syntax instead.

**Checking for Slot Content**
Before outputing a slot, you will usually check to ensure that a slot has content to render. In PHP, you would do it like this:
```php
if ($view['slots']->hasContent(['page_title', 'top1_title`, 'top1']) : ?>
<div class="row">
<?php echo $view['slots']->output('top1'); ?>
</div>
<?php endif ?>
```
As expected, the syntax for accomplishing this in Twig is very similar:
```twig
{% if slotHasContent(['page_title', 'top1_title', 'top1']) %}
<div class="row">
{{ slot('top1') }}
</div>
{% endif %}
```

**Assets**

We've also updated how you work with assets in your Twig layouts. Please see the reference table below for a clear understanding of how things will look.

# Comparison Table #

| Description                 | PHP                                                                | Twig                                                           |
|-----------------------------|--------------------------------------------------------------------|----------------------------------------------------------------|
| Extending a Layout          | `$view->extend(':Mauve:base.html.php')`                            | `{% extends ":Mauve:base.html.twig" %}`                        |
| Rendering a slot            | `$view['slots']->output('pageTitle', 'default content');`          | `{{ slot('pageTitle', 'default content') }}`                   |
| Checking a slot for content | `$view['slots']->hasContent(['page_title', 'top1_title', 'top1'])` | `{% if slotHasContent(['page_title', 'top1_title', 'top1']) %} |
| Output Scripts              | `$view['assets']->outputScripts('bodyOpen');`                      | `{{ outputScripts('bodyOpen') }}`                              |
| Output Head Declaration     | `$view['assets']->outputHeadDeclarations()`                        | `{{ outputHeadDeclarations() }}`                               |
| Output Styles               | `$view['assets']->outputStyles()`                                  | `{{ outputStyles() }}`                                         |
| Output System Scripts       | `$view['assets']->outputSystemScripts()`                           | `{{ outputSystemScripts() }}`                                  |
| Output System Styles        | `$view['assets']->outputSystemStylesheets()`                       | `{{ outputSystemStylesheets() }}`                              |
| Get Asset URL               | `$view['assets']->getUrl('themes/Mauve/css/mauve.css')`            | `{{ getAssetUrl('themes/Mauve/css/mauve.css') }}`              |