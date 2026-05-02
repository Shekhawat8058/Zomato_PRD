# Executive PRD: Multi-Restaurant Ordering Feature
**Product:** Zomato Food Delivery Platform  
**Feature:** Single Order from Multiple Restaurants  
**Date:** May 2, 2026  
**Status:** Draft  
**Author:** Product Management Team

---

## 1. Executive Summary

This PRD describes a new feature that enables users to order from multiple restaurants in a single transaction. The goal is to improve convenience, increase Average Order Value (AOV), and differentiate Zomato through a seamless multi-restaurant ordering experience.

**Key benefits:**
- Increase AOV by 15-25%
- Improve order frequency and cart conversion
- Lower perceived delivery overhead for users ordering from multiple restaurants
- Strengthen Zomato’s leadership in variety and convenience

---

## 2. Problem Statement

### Current State
Currently, users can place only one restaurant order per checkout. If a user wants items from multiple restaurants, they must place separate orders with separate delivery fees and separate tracking processes.

### User pain points
- High total delivery cost when ordering from multiple restaurants
- Multiple order flows and payment screens
- Confusing tracking for separate deliveries
- Cart abandonment when users want variety across restaurants

### Opportunity
- Group ordering and meals with diverse preferences
- Combining cuisines, desserts, and beverages in one trip
- Reducing friction for users who want convenience and flexibility

---

## 3. Goals & Success Metrics

### Objectives
- Launch a seamless multi-restaurant checkout experience
- Drive multi-restaurant order adoption
- Increase AOV and reduce cart abandonment

### Success metrics
- Multi-restaurant orders as % of total orders: 18-22% within 6 months
- AOV lift for multi-restaurant sessions: +18%
- Cart abandonment reduction in cross-restaurant flows: 10-15%
- User satisfaction lift (NPS): +3 to +5 points
- Multi-restaurant repeat rate: +5%

---

## 4. Proposed Solution

### Overview
Allow users to build a single cart containing items from multiple restaurants, pay once, and receive a unified delivery experience.

### User journey
- User browses Restaurant A and adds items
- User browses Restaurant B and adds items to the same cart
- User checks out once with one payment
- User tracks order through a unified order page

### Core functionality
- Multi-restaurant cart with restaurant grouping
- Unified checkout and single payment
- Consolidated delivery fee and logistics
- Centralized tracking and status updates
- Validation for compatible delivery zones and timing

---

## 5. Functional Requirements

### Frontend
- Cart UX that groups items by restaurant
- Real-time item availability and restaurant open status
- Consolidated order summary with clear cost breakdown
- Single checkout flow with one delivery address
- Unified tracking page with status for each restaurant

### Backend
- Multi-restaurant cart data model
- Order orchestration that creates restaurant-specific suborders internally
- Consolidated payment capture and payout distribution
- Delivery routing the driver through multiple restaurants
- Compatibility and validation checks for delivery zones

### Non-functional
- Cart load time <2s for multi-restaurant cart
- Checkout flow latency <5s
- Real-time update latency <500ms
- Resilience to partial fulfillment issues
- 99.95% uptime for order orchestration

---

## 6. Design Considerations

### Technical architecture
- Build with feature flag support for gradual rollout
- Maintain current single-restaurant flow as fallback
- Extend existing services instead of replacing them
- Use a modular multi-order orchestrator layer

### UX principles
- Keep the experience intuitive and familiar
- Make costs and ETAs transparent
- Provide clear guidance when restaurants cannot be combined
- Offer suggestions to complete the meal

### Business model
- Single delivery fee model with potential promotional incentives
- Maintain restaurant commission and payout flow
- Use multi-restaurant orders to increase customer lifetime value

---

## 7. User Stories

### Epic: Multi-Restaurant Ordering

**US-001:** As a user, I want to add items from multiple restaurants into one cart so I can order everything in a single checkout.
- Acceptance: Add items from restaurant A, then restaurant B, without losing the cart.

**US-002:** As a user, I want a single delivery fee and one ETA so I understand the total cost and delivery time.
- Acceptance: Checkout displays one delivery fee and one combined ETA.

**US-003:** As a user, I want to track the full multi-restaurant order in one place.
- Acceptance: The order page shows prep status for each restaurant and driver progress.

**US-004:** As a system, I need to validate that restaurants in the same order are eligible for combined delivery.
- Acceptance: The app prevents incompatible restaurant combinations and explains why.

**US-005:** As a user, I want rewards for using the multi-restaurant feature so I feel incentivized to try it.
- Acceptance: Reward points or discount is shown prior to checkout and applied to the order.

---

## 8. Rollout Plan

### Phase 1: MVP launch
- Launch to selected user segments in major metros
- Limit orders to 3 restaurants per checkout initially
- Validate logistics, UX, and partner readiness

### Phase 2: Expansion
- Broaden rollout across cities and more users
- Introduce restaurant recommendations, loyalty incentives
- Scale delivery routing capabilities

### Phase 3: General availability
- Open feature to all users
- Increase max restaurants per order if feasible
- Add advanced bundles and social ordering options

---

## 9. Risks & Mitigation

- Delivery complexity: mitigate with routing logic, driver incentives, and phased rollout
- Restaurant operations: manage through SLA definitions and clear communication
- Order failure: add robust validation, fallback flows, and easy rebooking
- Customer confusion: use strong UX, clear labeling, and educational prompts
- Fee perception: ensure consolidated fees are competitive versus separate orders

---

## 10. Team & Resources

- Product Manager: 1
- UX/Product Designer: 1
- Backend Engineers: 2
- Frontend Engineers: 2
- QA Engineers: 1
- DevOps/Infra support: 0.5
- Operations & marketing support: 1

Estimated timeline: 4-6 weeks for MVP, 4-8 weeks for expansion.

---

## 11. Success Criteria

- Successful MVP with <2% critical bug rate
- 15%+ AOV lift for multi-restaurant orders within 3 months
- 18-22% adoption among orders with multiple restaurants
- Improved cart conversion and retention metrics
- Positive user feedback on simplicity and convenience

---

## 12. Appendix

### Competitive context
- Swiggy does not currently support fully consolidated multi-restaurant checkout in India
- DoorDash and Uber Eats have partial solutions internationally
- Zomato can win by delivering a smoother, local-first experience

### Future enhancements
- AI-driven restaurant pairing
- Shared group order payments
- Multi-restaurant meal bundles
- Corporate multi-vendor catering
- Enhanced loyalty and rewards for consolidated orders
