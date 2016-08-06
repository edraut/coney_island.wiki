##Detailed Configuration Example
```ruby
case Rails.env
when 'development'
  ConeyIsland.config = {
    amqp_connection: {host: '127.0.0.1'},
    carousels: {
      default: { prefetch_count: 3 },
      cyclone: { prefetch_count: 3 },
      boardwalk: { prefetch_count: 1 }
    },
    log_level: 0,
    log: 'log/coney_island.log',
    notifier_service: 'Honeybadger'
  }
when 'staging','production'
  ConeyIsland.config = {
    amqp_connection_submitter: ENV['RABBITMQ_BIGWIG_TX_URL'],
    amqp_connection_worker: ENV['RABBITMQ_BIGWIG_RX_URL'],
    carousels: {
      default: { prefetch_count: 3, worker_count: 2 },
      cyclone: { prefetch_count: 3, worker_count: 2 },
      boardwalk: { prefetch_count: 1, worker_count: 2 }
    },
    log_level: 0,
    log: STDOUT,
    notifier_service: 'Honeybadger'
  }
end
```

**AMQP Connection**

The example back on the homepage shows an app that is connecting to RabbitMQ on the localhost. For RabbitMQ Bigwig on Heroku, you need to specify the publish and subscribe urls separately using `amqp_connection_submitter` and `amqp_connection_worker` as in the example above. If you use another RabbitMQ cloud service that has only a single url for both publishing and subscribing, use the `amqp_connection` option. The `amqp_connection`, `amqp_connection_submitter`, and `amqp_connection_worker` options all take either an amqp connection hash or a url string, as specified by the amqp gem in the connect method.
