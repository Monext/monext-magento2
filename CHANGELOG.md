## Changelog

### 1.2.26 - 2026-12-22
* Group payment methods in redirection configuration 

#### Environment (Development, QA validation)
Magento version: 2.4.9, 2.4.8


### 1.2.25 - 2026-05-09
* Obfuscation of the secret_key field in the configuration.
* Fix db_schema.xml error on duplicate wallet_id declaration

#### Environment (Development, QA validation)
Magento version: 2.4.8-p3

### 1.2.24 - 2026-01-16
* Add all sub categories in Monext mapping
* Change personalization configuration for CTA hover

#### Environment (Development, QA validation)
Magento version: 2.4.8-p3

### 1.2.23 - 2025-09-26
* Manage return url without valid transaction
* Bug Array to string conversion AllMethods, fix #5
* Hyva evolution for widget checkout onepage integration
* Monext rebranding with new logo
* Transmit CSP Nonce to widget (google pay, apple pay, samsung pay)
* Compatibility 2.4.8 and PHP 8.4

#### Environment (Development, QA validation)
Magento version: 2.4.7-p3, 2.4.8

### 1.2.22 - 2025-06-17
* Update API version from 21 to 34
* Capture triggered on event
* Display notification URL in backoffice
* Allow error messages personalization
* Automatic return to WP on payment ticket displayed
* Refactoring widget-api to share workflow with HyvaPayline
* Get module version from composer 
* Warning: Array to string conversion, fix #5
* Add configuration to transmit SoftDescriptor
* Truncate SKU on 50 char, fix #6

#### Environment (Development, QA validation)
Magento version: 2.4.7-p3, 2.4.6-p3

### 1.2.21 - 2025-02-04
* Add Floa payment compatibility
* Wallet: fix security and set updatePersonalDetails to 0
* Add display.rule.param in configuration to use in Smartdisplay
* Fix Patch\Data\UpdateCategoryMapping on database using a prefix

### 1.2.20 - 2024-11-14
* Add REC payment
* Add Klarna payment compatibility
* Update logos
* Update SDK dependency to fit rebranding monext/monext-php
* Fix cart restore on user payment cancelled
* Improve fr_FR translations
* Improve frontend redirect contracts template
* Add log visibility in backoffice

### 1.2.19 - 2024-05-23
* Redirect to ACS by default to keep compatibilty with 2.4.7 and CSP restrict mode
* Replace Setup/UpgradeSchema with db_schema.xml
* Refactoring widget-api.js
* Check transaction ID before cancel
* Fallback billing phone
* Update redirection logo for cofidis cahoc
* Fix configuration failover deactivation path

### 1.2.18 - 2023-12-13
* Clean i18n files and generalize LocalizedException
* Refactoring callPaylineApiDo methods and limit call to getWebPaymentDetails

### 1.2.17 - 2023-10-26
* Remove use of Magento\Quote\Api\Data\TotalsInterface
* Fix warning "Property declared dynamically" on PaymentManagement

### 1.2.16 - 2023-08-18
* Compatibility Magento 2.4.6 (remove Zend_Validate)
* Fix setup class UpdgradeIncrementIdToken

### 1.2.15 - 2022-11-30
* Fix tunnel loader
* Add several workflow to manage doWebPayment token usage
* Add configuration for customPaymentPageCode
* Add buyer information

### 1.2.14 - 2022-07-07
* Fix upgrade scripts
* Add debug level configuration
* Call GWPD to stop Payline notification
* Catch duplicate return to avoid cancel order
* Remove Magento_Paypal dependency
* Add domains to csp_whitelist.xml

### 1.2.13 - 2022-01-24
* Automatically call refund or reset API on amount error
* Add full management wallet from customer account
* Improvement configuration screen
* Add configuration parameters
* To manage behavior on payment error
* To disable failover mechanism
* Default category setting
* Fix log path for SDK
* Fix fr_FR translations
* Fix Payline version API to 21 (revert from 1.2.12)

### 1.2.12 - 2021-08-01
* Add EQUENS payment
* Add configuration to manager technical errors
* Prevent multiple transaction for one order
* Prevent cancelled order creation when no Payline transaction

### 1.2.11 - 2021-06-30
* Fix multi store configuration
* Fix error on product without category

### 1.2.10 - 2021-03-30
* Add csp_whitelist.xml
* Empty mini cart after payment
* Remove ascci encoding and substr
* Increase Payline version API from 16 to 21

### 1.2.9 - 2020-10-31
* Add NX payment
* Fix on setup script to prevent error using magento/data-migration-tool
* System config field "Delivery expected delay" is required
* Compatible Magento >= 2.3

### 1.2.8.1 - 2020-08-31
* Change comment documention URLs
* Fix sur language_code for Oney
* Move config constants

### 1.2.8 - 2020-07-13
* Fix on wallet with Paypal contract
* Fix default config path with 4 levels

### 1.2.7 - 2020-06-25
* Add new payment method: Oney
* Fix on wallet with Paypal contract
* Fix default config path with 4 levels

### 1.2.6 - 2020-05-11
* Handle return errors messages into checkout
* Improve log level management
* Fix multi point of sell contracts 
