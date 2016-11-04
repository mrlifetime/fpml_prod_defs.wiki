This page describes intended design of product definitions FpML schema, explanations of schema structure and business rules that govern message construction and parsing.

## Intended use

FpML product definitions view is intended for transmitting interest rate derivative product definitions in bulk. The primary users of this view are intended to be execution venues that provide trading of such securities (for example, SEFs, MTFs, etc) as well as their customers.

The primary use case is for an execution venue customer to request product definitions of all (or a subset of) products that the execution venue supports via some sort of a protocol such as FIX (not covered by the schema view), upon receiving such request, execution venue software responds with a message which embeds FpML payload with product definitions. Product definitions view is intended to facilitate creation and parsing of this payload.

## Rationale

Interest rate derivatives are complex OTC products. Market participants around the world are working on ways to standardise how these products are traded, described and identified. While more standard financial instruments can be identified via standard identification schemes, interest rate derivatives currently lack a widely accepted identification scheme. It is therefore problematic to share product definitions between market participants. FpML product definitions view aims to provide an XML schema that defines a standard way to represent and transmit interest rate derivative schema definitions. Leveraging existing FpML schemas it can be extended to support other asset classes as well.

## General structure

Product definitions document comprises of a _header_ structure, that contains metadata associated with the payload, and a list of product definitions.

Product definitions are broadly divided into two categories:

1. Single product definitions 
2. Package trade definitions - package trade definitions describe "pre-canned" package structure that comprise of 2 or more single product definitions

## Header

## Single product definitions

## Package trade definitions
