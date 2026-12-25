---
title: My Favorite Recipes
description: Place to store my favorite things to make and eat
permalink: /recipes
layout: default
---

[Back](/recipes) 

{%- for recipe in site.data.my_recipes %}
- [{{recipe.title}}]({{recipe.permalink}}) 
{%- endfor %}





