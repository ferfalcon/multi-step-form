# Subscription Request Demo

This context covers the multi-step journey for submitting a request in a portfolio demo, not signing up for a live service.

## Language

**Form Draft**:
The visitor’s working entries and selections in the form. A draft is not itself a saved **Subscription Request**.

**Intended Submission**:
One decision to submit a reviewed **Form Draft**. It may involve more than one **Submission Attempt**, but can result in at most one saved **Subscription Request**.

**Submission Attempt**:
A single try at submitting a **Form Draft** for an **Intended Submission**.

**Subscription Request**:
The saved result of a successful **Submission Attempt**, containing the visitor’s entered **Personal Information** and one **Subscription Configuration**. It is not an active subscription and does not involve payment.
_Avoid_: Subscription, order

**Private Request Reference**:
A reference given on confirmed success that helps an authorized project operator identify the **Subscription Request** for early deletion. It does not grant access to the record or authorize deletion by itself.

**Personal Information**:
In the form, the visitor’s entered Name, Email Address, and optional Phone Number. The entries may be fictional and are checked for format, not identity or contactability.

**Subscription Configuration**:
A selection of exactly one **Plan**, one **Billing Period**, and zero or more distinct **Add-ons**.
_Avoid_: Cart

**Plan**:
The required base offering in a **Subscription Configuration**.

**Billing Period**:
The interval for the displayed recurring prices and total of an entire **Subscription Configuration**, including its **Plan** and selected **Add-ons**. It does not schedule a charge.

**Add-on**:
An optional extra that accompanies a **Plan**. It cannot replace the required **Plan**.

**Recurring Total**:
The sum of the applicable catalog prices for the **Plan** and selected **Add-ons** in a **Subscription Configuration**, all for its **Billing Period**. It is a demonstration amount, not a charge.

**Confirmed Submission Failure**:
A submission outcome in which it is known that the **Intended Submission** did not result in a saved **Subscription Request**.

**Uncertain Submission Outcome**:
A submission outcome in which the visitor has not received confirmation and cannot tell whether the **Intended Submission** resulted in a saved **Subscription Request**.
