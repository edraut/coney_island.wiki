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