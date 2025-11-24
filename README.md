# Fincrop - Financial Analytics Database Project

## Project Overview
Fincrop is a financial analytics database project designed to model enterprise banking operations. It provides a robust relational schema covering client management, portfolio holdings, trading transactions, risk metrics, loans, compliance, and employee performance. The project emphasizes advanced SQL analytics demonstrating cumulative portfolio valuation, trader rankings, revenue growth, and market technical analysis.

## Features
- Comprehensive relational schema with 20 normalized tables across seven domains: clients, accounts, securities, trading, products, risk compliance, cash & lending, market data.
- Analytical queries using advanced SQL: window functions, CTEs, moving averages, ranking, and year-over-year calculations.
- Support for portfolio performance monitoring, trader performance evaluation, market signal generation, and revenue analysis.
- Detailed data integrity with constraints, normalization, and relationship enforcement.

## Technology Stack
- Database: MySQL 8.0+
- Query Language: Advanced SQL (window functions, joins, aggregations)
- Development Tools: VS Code, GitHub
- Version Control: Git

## Database Schema Overview
Key tables include:
- `clients`, `relationship_managers`, `branches`
- `accounts`, `portfolio_holdings`, `asset_classes`, `securities`
- `transactions`, `traders`, `orders`, `market_prices`
- `risk_metrics`, `compliance_events`
- `loans`, `loan_payments`, `cash_movements`
- `exchange_rates`, `employee_performance`
- `financial_products`, `product_subscriptions`

## Analytical Highlights
- Portfolio valuation trends over time with running totals.
- Trader monthly transaction rankings identifying top performers.
- Moving average crossover technical signals for stocks like Apple.
- Quarterly revenue growth and commission analysis for relationship managers.
- Supports compensation planning and trading strategy development.

## Getting Started

### Prerequisites
- Install MySQL 8.x or compatible RDBMS.
- Git for version control.
- VS Code or preferred SQL editor.

### Installation & Setup
1. Clone the repository:
   ```
   git clone https://github.com/kavya6170/Fincrop.git
   ```
2. Import the schema:
   - Run `fincrop_schema.sql` in your MySQL environment to create tables.
3. Load data and analytical queries:
   - Use `fincrop.sql` file to execute example analytical queries.
4. Customize and extend as needed.

### Usage
- Use SQL queries from `fincrop.sql` as templates for portfolio and trading analysis.
- Modify or add new queries for specific financial analytics or reports.
- Integrate with dashboards or ETL pipelines for real-time analytics.

## Contribution
Feel free to fork, raise issues, or submit pull requests to enhance features, add new analytics, or improve schema design.

## License
This project is open-source and free to use for learning and portfolio purposes.
