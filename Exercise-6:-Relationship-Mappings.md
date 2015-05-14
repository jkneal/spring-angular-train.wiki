## Goals

During this exercise we'll create a few new objects and set up several different types of relationships between them and our existing objects.

## Instructions

1. Create `OrderItem` and `Category` classes

1. Add customer ID column to order

1. Add OneToMany mapping from `Customer` to `Order` which is lazy and from `Order` to `OrderItem` which is not lazy

1. Add ManyToOne mapping from `Order` to `Customer` and from `OrderItem` to `Order`

1. Add a ManyToMany mapping between the `Category` and `Product` classes which is lazy

## Verification
