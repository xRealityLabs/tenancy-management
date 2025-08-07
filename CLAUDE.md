# CLAUDE.md - ESD Tenancy Management and Automation

This file provides guidance to Claude Code when working with the ESD Tenancy Management and Automation project.

## Project Overview

**Purpose**: Comprehensive system for managing and automating tenancy operations within the ESD (Enterprise Solutions Delivery) environment.

**Key Features**:
- Tenant provisioning and lifecycle management
- Configuration management and policy enforcement
- Real-time monitoring and analytics
- Automation framework for routine operations
- Integration with ESD infrastructure

## Technology Stack

- **Backend**: [To be determined - likely Node.js/Python/C#]
- **Database**: [To be determined - likely SQL Server/PostgreSQL]
- **API**: RESTful API with OpenAPI/Swagger documentation
- **Authentication**: Integration with ESD identity services
- **Monitoring**: Custom metrics and alerting system
- **Infrastructure**: Container-based deployment (Docker/Kubernetes)

## Project Structure

```
tenancy-management/
├── docs/                   # Documentation (architecture, API, deployment)
├── src/                    # Source code
│   ├── api/               # API endpoints and controllers
│   ├── services/          # Business logic and services
│   ├── models/            # Data models and schemas
│   ├── utils/             # Utility functions and helpers
│   └── config/            # Application configuration
├── scripts/               # Automation and deployment scripts
├── config/                # Environment-specific configurations
├── tests/                 # Unit, integration, and end-to-end tests
├── tools/                 # Development and maintenance tools
├── examples/              # Usage examples and sample configurations
└── infrastructure/        # Infrastructure as Code (IaC) files
```

## Key Files

- `README.md`: Project overview and getting started guide
- `docs/architecture.md`: System architecture documentation
- `docs/api-reference.md`: Complete API documentation
- `docs/deployment-guide.md`: Deployment and configuration guide
- `config/`: Environment-specific configuration files
- `.gitignore`: Git ignore patterns for sensitive and generated files

## Development Workflow

### Setup Commands
```bash
# [To be determined based on technology choice]
# Example for Node.js:
npm install
npm run build
npm run dev

# Example for Python:
python -m venv venv
source venv/bin/activate  # or venv\Scripts\activate on Windows
pip install -r requirements.txt
python -m src.main

# Example for .NET:
dotnet restore
dotnet build
dotnet run
```

### Testing Commands
```bash
# Unit tests
[test command to be determined]

# Integration tests
[integration test command to be determined]

# End-to-end tests
[e2e test command to be determined]
```

### Linting and Code Quality
```bash
# Code linting
[lint command to be determined]

# Code formatting
[format command to be determined]

# Security scanning
[security scan command to be determined]
```

## Configuration Management

### Environment Variables
- `DATABASE_URL`: Database connection string
- `API_PORT`: API server port (default: 8080)
- `LOG_LEVEL`: Logging level (DEBUG, INFO, WARN, ERROR)
- `ESD_API_ENDPOINT`: ESD infrastructure API endpoint
- `ESD_API_KEY`: Authentication key for ESD services
- `ENVIRONMENT`: Current environment (development, staging, production)

### Configuration Files
- `config/app.yaml`: Application settings
- `config/database.yaml`: Database configuration
- `config/integrations.yaml`: External service configurations
- `config/monitoring.yaml`: Monitoring and alerting settings

## Security Considerations

### Sensitive Data
- Never commit API keys, passwords, or certificates to version control
- Use environment variables or secure secret management for sensitive data
- Database connection strings should be stored securely
- ESD integration credentials must be protected

### Access Control
- All API endpoints require authentication
- Role-based access control (RBAC) for different operations
- Audit logging for all tenant management operations
- Principle of least privilege for service accounts

## ESD Integration Points

### Infrastructure Services
- Identity and Access Management (IAM)
- Network and Security Services
- Storage and Compute Resources
- Monitoring and Logging Platforms

### Data Sources
- Tenant configuration repositories
- Performance metrics databases
- Audit and compliance systems
- Business intelligence platforms

## Common Operations

### Tenant Management
```bash
# Create new tenant
[command to be added]

# Update tenant configuration
[command to be added]

# Monitor tenant health
[command to be added]

# Scale tenant resources
[command to be added]
```

### Automation Tasks
```bash
# Run scheduled maintenance
[command to be added]

# Execute policy compliance check
[command to be added]

# Generate reports
[command to be added]
```

## Troubleshooting

### Common Issues
1. **Database connection failures**: Check connection string and database availability
2. **API authentication errors**: Verify ESD API keys and permissions
3. **Configuration validation errors**: Review configuration file syntax and required fields
4. **Resource allocation failures**: Check available capacity and quotas

### Debug Information
- Application logs: Location and format to be determined
- Performance metrics: Available through monitoring dashboard
- Health check endpoints: `/health`, `/health/db`, `/health/external`

## Documentation

### API Documentation
- Interactive API documentation available at `/api/docs` (when running)
- OpenAPI/Swagger specification in `docs/api-spec.yaml`
- Postman collection in `tools/postman/`

### Architecture Documentation
- System architecture diagrams in `docs/architecture.md`
- Database schema documentation in `docs/database-schema.md`
- Integration patterns in `docs/integrations.md`

## Development Guidelines

1. **Code Standards**: Follow ESD coding standards and best practices
2. **Testing**: Maintain high test coverage (minimum 80%)
3. **Documentation**: Update documentation for all new features
4. **Security**: Conduct security reviews for all changes
5. **Performance**: Monitor and optimize system performance
6. **Compliance**: Ensure all changes meet ESD compliance requirements

## Deployment

### Environments
- **Development**: Local development and testing
- **Staging**: Pre-production testing and validation
- **Production**: Live production environment

### Deployment Process
1. Code review and approval
2. Automated testing in CI/CD pipeline
3. Security and compliance validation
4. Staging deployment and testing
5. Production deployment with monitoring
6. Post-deployment verification

## Monitoring and Observability

### Key Metrics
- Tenant provisioning success rate
- API response times and error rates
- Resource utilization and capacity
- Security events and audit logs

### Alerting
- Critical system failures
- Performance degradation
- Security incidents
- Capacity thresholds

### Dashboards
- Real-time system health
- Tenant status overview
- Performance metrics
- Business intelligence reports