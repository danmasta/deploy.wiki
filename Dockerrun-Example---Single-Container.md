### Dockerrun Example - Multi-Container
*Deploy can interpolate values from your dockerrun template, just use handlebar syntax*
```json
{
  "AWSEBDockerrunVersion": 2,
  "volumes": [
  ],
  "containerDefinitions": [
    {
      "name": "{{ebApp}}",
      "image": "{{ecrUri}}:{{version}}",
      "essential": true,
      "memory": 512,
      "mountPoints": [
        {
          "sourceVolume": "awseb-logs-{{ebApp}}",
          "containerPath": "/var/log/app"
        }
      ],
      "portMappings": [
        {
          "hostPort": 80,
          "containerPort": 8080
        }
      ],
      "logConfiguration": {
        "logDriver": "awslogs",
        "options": {
          "awslogs-group": "{{ebEnv}}-app",
          "awslogs-region": "{{region}}"
        }
      }
    }
  ]
}
```
