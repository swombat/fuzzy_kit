# Nice Partials

[Nice Partials](https://github.com/bullet-train-co/nice_partials) enhances Rails view partials with named content areas. It's a lightweight alternative to ViewComponent that keeps you in "just partials" territory.

## Why Nice Partials?

- Named content sections scoped to each partial (no global `content_for` leakage)
- Full Rails view context and helper access
- Zero breaking changes to existing partials
- Chainable API with built-in view helper support

## Basic Usage

### Defining a Partial

```erb
<%# app/views/components/_card.html.erb %>
<div class="card">
  <%= partial.image %>
  <div class="card-body">
    <h5 class="card-title"><%= partial.title %></h5>
    <% if partial.body? %>
      <p class="card-text"><%= partial.body %></p>
    <% end %>
  </div>
</div>
```

### Rendering with Content

```erb
<%= render "components/card" do |partial| %>
  <% partial.title "My Card Title" %>
  <% partial.body do %>
    Card body content goes here...
  <% end %>
  <% partial.image do %>
    <%= image_tag "example.jpg", alt: "Example" %>
  <% end %>
<% end %>
```

## Key Features

### Passing Options as HTML Attributes

```erb
<%= render "components/card" do |partial| %>
  <% partial.title "Content", class: "text-xl", data: { controller: "title" } %>
<% end %>
```

In the partial, use `partial.title.options` to output attributes:

```erb
<h1 <%= partial.title.options %>><%= partial.title %></h1>
```

Output: `<h1 class="text-xl" data-controller="title">Content</h1>`

### Tag Building Shorthand

Auto-generate HTML elements with options applied:

```erb
<%= partial.title.h1 %>
```

Equivalent to: `<%= tag.h1 partial.title.to_s, partial.title.options %>`

### Chaining View Helpers

Append Rails helpers directly:

```erb
<% partial.title.t ".title" %>
<% partial.body.render "form", object: @object %>
<% partial.image.image_tag "example.jpg" %>
```

### Required vs Optional Content

```erb
<%# Raises if title not provided %>
<h1><%= partial.title.required %></h1>

<%# Only renders if body provided %>
<%= partial.body.optional.then do |body| %>
  <p class="text-gray-600"><%= body %></p>
<% end %>
```

### I18n Shorthand

Set multiple translated sections at once:

```erb
<% partial.t :title, description: :header %>
```

Equivalent to:

```erb
<% partial.title t(".title") %>
<% partial.description t(".header") %>
```

### Passing Content Between Partials

Transfer content from outer to inner partials:

```erb
<%= render "components/card" do |cp| %>
  <% cp.content_from partial, :title, byline: :header %>
<% end %>
```

Or slice multiple values:

```erb
<%= render "components/card", partial.slice(:title, :byline) %>
```

## Documentation

- [GitHub Repository](https://github.com/bullet-train-co/nice_partials)
