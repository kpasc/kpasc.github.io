---
title: My Recipes
description: Place to store my favorite things to make and eat
permalink: /recipes
layout: default
---

<link rel='stylesheet' href="styles.css">

# Eventually will remove these links, this will be recpies only

<p class="links_flex_box">
<a href="/">Home</a>
<a href="/btfb">BTFB</a>
<a href="/antifa">ANTIFA</a>
<a href="/books">My Books</a>
</p>

<!--[{{recipe.title}}]({% link {{recipe.slug}} %})   -->
<!--[{{page.title}}]({% link tamale_pie.md %})  -->

{%- for recipe in site.data.my_recipes %}
- {{recipe.title}} 
{%- endfor %}





