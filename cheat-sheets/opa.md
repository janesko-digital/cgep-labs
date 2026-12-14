opa test -v policies/

opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.sc28.deny --format=pretty
opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.ac3.deny  --format=pretty
opa eval -d policies -i terraform/primitives/policy-fixture/plan.json data.compliance.cm6.deny  --format=pretty


Rego rule
deny contains msg if {        # "add msg to the deny set when..."
    some resource in input...  # ...there's a resource in the plan...
    resource.type == "..."     # ...of this type...           (these lines are ANDed)
    not has_cmek(resource)     # ...that fails this check...
    msg := sprintf("...", [..]) # ...and here's the message to record.
}
