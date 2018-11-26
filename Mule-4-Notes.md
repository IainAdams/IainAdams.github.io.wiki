## Anypoint Access Management

Access Management for the Anypoint Platform. 

### Identity Management

You can use MuleSoft user administration or define an external federated identity through either:
1. OpenID Connect
   - Supports dynamic and manual registration for OpenID Connect providers (i.e. MuleSoft is trying to access your details. Allow/Refuse (Dynamic))
2. SAML 2.0

If using SSO (OIDConnect or SAML) then user administration is responsibility of the IDP.

Anypoint Private Cloud Edition supports the configuration of LDAP as Identity Provider.

### Roles

The first user to join an Organization gets assigned the Organization Administrators role by default. Other users can be associated with the role but there is only ever 1 Organization owner.

### Business Groups

Within an organisation, users can create Business Groups (or sub-organizations) which themselves can have business groups. Business Groups need to be activated by MuleSoft - they are not enabled by default.

Business Groups can be assigned some or all of the vCores available to your organization (per environment) so that they can be used for CloudHub deployments for that Business Group.

Allocating vCores to a business group makes those vCores available only to that business group, which makes them unavailable to the parent organization.

### Roles

A role is a set of pre-defined permissions for each product component within Anypoint Platform. Roles are product specific. You can assign individuals to a role, or you can assign a role to another role.

Anypoint Platform provides two types of roles:

Default roles: roles that are created automatically when an organization or business group is created. These roles provide permissions and access to core functionality of Anypoint Platform. You can modify default roles by assigning users or other roles. However, you cannot delete a default role.

Custom roles: roles that a user can create, customize, and delete. You can assign users or roles to a custom role. You can also associate a custom role to a specific application. For example, you can create a custom role called Application Designer and assign that role to the Design Center application. This enables users assigned the Application Designer role to access the Design Center application.

Roles can be applied at the master organization level as well as at the business group level.

#### Role Mapping

You can set up your Anypoint Platform organization so that when a SAML user belongs to certain groups, Anypoint Platform automatically grants certain equivalent roles in your Anypoint Platform organization.

