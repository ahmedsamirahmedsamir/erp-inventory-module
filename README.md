<img align="right" src=".github/icon.svg" width="84" height="84" alt="A folded carton with a gold packing strip">

# ERP Inventory Module

[Discussions](https://github.com/ahmedsamirahmedsamir/erp-inventory-module/discussions) · [Contributing](CONTRIBUTING.md) · [Support](SUPPORT.md) · [Code of conduct](CODE_OF_CONDUCT.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

A comprehensive inventory management module for the LinearBits ERP system.

## Features

- Product catalog with categories and variants
- Stock level tracking with low stock alerts
- Warehouse and location management
- Stock movements and adjustments
- Serial/batch tracking
- Cycle counts and audits

## Installation

This module can be installed through the LinearBits ERP Marketplace or directly from GitHub.

## Usage

Once installed, the Inventory module will be available in your ERP navigation menu under "Inventory".

## API Endpoints

- `GET /api/v1/inventory/products` - List products
- `POST /api/v1/inventory/products` - Create product
- `PUT /api/v1/inventory/products/{id}` - Update product
- `DELETE /api/v1/inventory/products/{id}` - Delete product
- `GET /api/v1/inventory/categories` - List categories
- `GET /api/v1/inventory/stock` - Stock levels
- `POST /api/v1/inventory/stock/adjust` - Stock adjustment

## Permissions

- `inventory.products.view` - View products
- `inventory.products.create` - Create products
- `inventory.products.edit` - Edit products
- `inventory.products.delete` - Delete products
- `inventory.stock.view` - View stock levels
- `inventory.stock.adjust` - Adjust stock levels

## Database Tables

This module uses the following database tables:
- `products` - Product catalog
- `product_categories` - Product categories
- `warehouses` - Warehouse locations
- `stock_locations` - Stock locations within warehouses
- `stock_movements` - Stock movement history
- `stock_adjustments` - Stock adjustments

## License

See the [MIT License](LICENSE).

## Support

[Ask a question](https://github.com/ahmedsamirahmedsamir/erp-inventory-module/discussions) or [report a bug](https://github.com/ahmedsamirahmedsamir/erp-inventory-module/issues/new/choose). See [Support](SUPPORT.md) for what to include.
