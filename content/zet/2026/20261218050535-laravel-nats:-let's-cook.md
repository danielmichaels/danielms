+++
title = "Laravel NATS: let's cook"
categories = ["zet"]
tags = ["zet"]
slug = "laravel-nats:-let's-cook"
date = "2026-12-18 00:00:00 +0000 UTC"
draft = "false"
ShowToc = "true"
mermaid = "true"
+++

# Laravel NATS: let's cook

[Laravel-go] launched a couple of weeks ago. Go has sorely been lacking a Laravel/Django/Rails framework. Put your pitchforks down; theres been some attempts but none with the heritage and business behind it like Laravel.

Go is successful because its great *and* its controlled by Google. Good projects need direction - a leader. And, they need money. Otherwise the contributors can, and do burn out. That's human nature.

This is why I'm putting time into [laravel-go]. I think it'll survive if not thrive.

I also love [NATS].

And Laravel Go offers hooks into its application so you can leverage other
drivers for:

- [queues](https://laravel.com/go/docs/main/queues),
- [cache](https://laravel.com/go/docs/main/cache),
- [events](https://laravel.com/go/docs/main/events),
- [feature flags](https://laravel.com/go/docs/main/feature-flags),
- [tasks](https://laravel.com/go/docs/main/tasks),
- [workflows](https://laravel.com/go/docs/main/workflows), and more.

Which is why I have started work on [laravel-nats] for Go. It currently supports:

- [Queues](https://github.com/danielmichaels/laravel-nats/blob/main/docs/queues.md) backed by JetStream, including delayed jobs and redelivery.
- [Cache and distributed locks](https://github.com/danielmichaels/laravel-nats/blob/main/docs/cache.md) backed by JetStream key-value stores.
- [Sessions](https://github.com/danielmichaels/laravel-nats/blob/main/docs/sessions.md).
- [Feature flags](https://github.com/danielmichaels/laravel-nats/blob/main/docs/feature-flags.md).
- [Events and messaging](https://github.com/danielmichaels/laravel-nats/blob/main/docs/messaging.md): publishing, subscriptions, listeners, and durable consumers.
- [Request/reply](https://github.com/danielmichaels/laravel-nats/blob/main/examples/events/README.md) for communicating with other NATS services.
- A [transactional outbox](https://github.com/danielmichaels/laravel-nats/blob/main/docs/outbox.md) for publishing messages after database transactions commit.

The queue driver also supports [workflows, notifications, scheduled jobs, and queued event listeners](https://github.com/danielmichaels/laravel-nats/blob/main/examples/workflow/README.md).

To show it all in action.. I said claude make a fun demo and it said *let me cook*

And now we have [JetStream Pizza][jp]

[Laravel-go]: https://laravel.com/go
[laravel-nats]: https://github.com/danielmichaels/laravel-nats
[nats]: https://nats.io
[jp]: https://laravel-nats-pizza.fly.dev/
