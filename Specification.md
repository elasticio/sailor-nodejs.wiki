Sailor .env variables: 

TASK - JSON-encoded task to execute.
STEP_ID - step ID to execute (like "step_1", "step_2" etc.)

AMQP_URI - RabbitMQ URI
LISTEN_MESSAGES_ON=5559edd38968ec0736000003:test_exec:step_1:messages - Name of the queue to get incoming messages from.
PUBLISH_MESSAGES_TO=5527f0ea43238e5d5f000002_exchange - Rabbit exchange to publish messages to.
ERROR_ROUTING_KEY=5559edd38968ec0736000003.test_exec.step_1.error - Routing key for errors.
REBOUND_ROUTING_KEY=5559edd38968ec0736000003.test_exec.step_1.rebound - Routing key for rebounds.
DATA_ROUTING_KEY=5559edd38968ec0736000003.test_exec.step_1.message - Routing key for outgoing messages.