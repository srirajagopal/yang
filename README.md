# yang
# Annotated YANG Model with Node Types

This page shows a single illustrative YANG model containing the major YANG node types in one place.  
Each node type is labeled inside the model and explained in plain language so students can connect syntax to purpose.

---

## Color / Category Legend

- **Blue category** = Structural nodes
- **Green category** = Value / data nodes
- **Red category** = Logic / relationship nodes
- **Purple category** = Reuse / extension nodes
- **Orange category** = Operations / events

> If you host this on GitHub, standard Markdown will not support custom text colors directly.  
> To preserve colors, this file uses small inline HTML badges, which GitHub Markdown does support.

---

## Annotated Example Model

```yang
module example-network {
  namespace "http://example.com/example-network";
  prefix ex;

  import ietf-inet-types { prefix inet; }

  organization "Example Organization";
  description
    "Illustrative YANG model showing common node types in one file.";

  // TYPEDEF [Reusable custom type]
  // What it does: Defines a custom type that can be reused by multiple leaves.
  typedef percent {
    type uint8 {
      range "0..100";
    }
    description "Percentage value.";
  }

  // GROUPING [Reusable block of nodes]
  // What it does: Defines a reusable structure that can later be inserted with 'uses'.
  grouping common-interface-config {
    description "Reusable interface configuration block.";

    // LEAF [Single value]
    // What it does: Stores one scalar value.
    leaf enabled {
      type boolean;
      default "true";
      description "Administratively enable or disable interface.";
    }

    // LEAF [Single value]
    // What it does: Stores one MTU value.
    leaf mtu {
      type uint16;
      description "Interface MTU.";
    }
  }

  // CONTAINER [Structural grouping node]
  // What it does: Groups related child nodes into a hierarchy.
  container system {
    description "Top-level system container.";

    // LEAF [Single value]
    // What it does: Stores one hostname.
    leaf hostname {
      type string;
      mandatory true;
      description "Device hostname.";
    }

    // LEAF-LIST [Multiple simple values]
    // What it does: Stores many simple values of the same type.
    leaf-list dns-servers {
      type inet:ip-address;
      description "List of DNS servers.";
    }

    // CHOICE [Mutually exclusive alternatives]
    // What it does: Selects one of several branches.
    choice login-method {
      description "Choose one login authentication style.";

      // CASE [One branch of a choice]
      // What it does: Defines one alternative under the choice.
      case local-login {
        leaf local-user-db {
          type boolean;
          default "true";
          description "Use local user database.";
        }
      }

      // CASE [Alternative branch of the same choice]
      // What it does: Defines another exclusive option.
      case radius-login {
        leaf radius-server {
          type inet:ip-address;
          description "RADIUS server address.";
        }
      }
    }
  }

  // CONTAINER [Structural grouping node]
  // What it does: Holds all interface-related data.
  container interfaces {
    description "Container for interface list.";

    // LIST [Repeated keyed entries]
    // What it does: Represents multiple interface entries, each identified by name.
    list interface {
      key "name";
      description "Interface entries.";

      // LEAF [Key value]
      // What it does: Stores the unique name of each interface.
      leaf name {
        type string;
        description "Interface name.";
      }

      // USES [Insert grouping contents]
      // What it does: Reuses the nodes defined in 'common-interface-config'.
      uses common-interface-config;

      // CONTAINER [Nested configuration block]
      // What it does: Holds configuration parameters.
      container config {
        description "Config parameters.";

        // LEAF [Single value]
        // What it does: Stores one description string.
        leaf description {
          type string;
          description "Interface description.";
        }

        // LEAF using TYPEDEF [Single value with reusable type]
        // What it does: Stores one threshold using the custom 'percent' type.
        leaf utilization-threshold {
          type percent;
          description "Utilization alarm threshold.";
        }
      }

      // CONTAINER [Operational state block]
      // What it does: Holds actual runtime state instead of intended configuration.
      container state {
        config false;
        description "Operational state data.";

        // LEAF [Operational value]
        // What it does: Stores one operational status value.
        leaf oper-status {
          type enumeration {
            enum up;
            enum down;
            enum testing;
          }
          description "Operational status.";
        }

        // LEAF [Counter value]
        // What it does: Stores one inbound octet counter.
        leaf in-octets {
          type uint64;
          description "Incoming octets counter.";
        }
      }
    }
  }

  // CONTAINER [Structural grouping node]
  // What it does: Groups service definitions.
  container services {
    description "Service definitions.";

    // LIST [Repeated keyed entries]
    // What it does: Holds multiple service entries.
    list service {
      key "service-id";
      description "Configured services.";

      // LEAF [Single value]
      // What it does: Stores the unique service identifier.
      leaf service-id {
        type string;
        description "Unique service identifier.";
      }

      // LEAFREF [Reference to another node]
      // What it does: Refers to an existing interface name elsewhere in the model.
      leaf bound-interface {
        type leafref {
          path "/interfaces/interface/name";
        }
        description "Reference to an existing interface.";
      }
    }
  }

  // AUGMENT [Extend an existing model location]
  // What it does: Adds new nodes under a place that already exists.
  augment "/interfaces/interface/state" {
    description "Add extra operational data to interface state.";

    // LEAF [Added value node]
    // What it does: Adds one more value to the augmented subtree.
    leaf last-change {
      type string;
      description "Timestamp of last state change.";
    }
  }

  // RPC [Operation]
  // What it does: Defines an invokable action instead of persistent data.
  rpc clear-interface-counters {
    description "Clear counters on an interface.";

    input {
      // LEAF [RPC input parameter]
      // What it does: Provides the interface name to the operation.
      leaf interface-name {
        type string;
        description "Interface whose counters will be cleared.";
      }
    }

    output {
      // LEAF [RPC output parameter]
      // What it does: Returns the result of the operation.
      leaf result {
        type string;
        description "Operation result.";
      }
    }
  }

  // NOTIFICATION [Event emitted by the system]
  // What it does: Defines an asynchronous event message.
  notification interface-down {
    description "Generated when an interface goes down.";

    // LEAF [Notification field]
    // What it does: Carries the affected interface name.
    leaf interface-name {
      type string;
      description "Affected interface.";
    }

    // LEAF [Notification field]
    // What it does: Carries the reason for the event.
    leaf reason {
      type string;
      description "Reason for failure.";
    }
  }
}
