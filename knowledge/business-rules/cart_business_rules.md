# Business rules

**Document Title:** Cart business rules  
**Description:** Business rules, policies, and constraints governing Cart behaviour  
**Version:** v0.1  
**Owner:** Vikram Visweswara  
**Last Updated:** 24/07/2026

> Placeholder — add business rule entries below. Squad Pulse will use this file once populated.

## BR-001 - Mixed 1P and 3P cart

| Field | Details |
|---|---|
| Rule | A single cart may contain both 1P (first-party) and 3P (marketplace) SKUs |
| Applies to | Cart, availability, shipping, checkout |
| Source | Glossary GL-002 |
| Notes | Impacts availability API, shipping rate calculator, and fulfilment logic |

## BR-002 - Gift card refund policy

| Field | Details |
|---|---|
| Rule | Gift card payments must be refunded as gift cards only |
| Applies to | Refunds, CSC operations |
| Source | Asset AST-009 |
| Notes | CSC uses gift card refund registry to fulfil refunds |
