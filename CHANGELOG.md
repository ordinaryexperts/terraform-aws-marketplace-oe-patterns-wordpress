# Unreleased

# 3.3.0

* Update to OE WordPress Pattern version 3.3.0 - security fix: a new stack no longer serves the public WordPress installer (`/wp-admin/install.php`). Before, whoever opened the site first could create the administrator account and take over the site. The instance now installs WordPress at first boot, before Apache starts. The administrator login is the `username` (`admin`) and `password` keys of the `<stack name>/wordpress/secret` secret in AWS Secrets Manager. See the pattern repo CHANGELOG for details.
* Updating an existing stack replaces the instances (rolling update). Sites that are already installed keep their content and passwords; nothing is reinstalled.
* Deleting the stack now schedules the `<stack name>/instance/credentials` secret for deletion with a 7-day recovery window (it used to be left behind).
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv330`, which the module leaves at its default); `template_url` updated to the new Marketplace-hosted version

# 3.2.2

* Update to OE WordPress Pattern version 3.2.2 - the ALB health check uses a new `/elb-check` script in the AMI, and instances signal CloudFormation only after it answers 200. See the pattern repo CHANGELOG for details. Updating an existing stack replaces the instances (brief 502s possible for about 2 minutes).
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv322`, which the module leaves at its default); `template_url` updated to the new Marketplace-hosted version

# 3.2.1

* Update to OE WordPress Pattern version 3.2.1 - secret-file permissions on the instance (applied when instances are replaced), oe-patterns-cdk-common 4.11.0 (the ASG system log group now keeps logs for 90 days instead of 2 years) and a rebuilt Debian 13 AMI. WordPress 7.2 is unchanged. See the pattern repo CHANGELOG for details; `connect-to-db` now needs `sudo`.
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv321`, which the module leaves at its default); `template_url` updated to the new Marketplace-hosted version

# 3.2.0

* Update to OE WordPress Pattern version 3.2.0 - WordPress 7.2 for new deployments (was 7.0.2)
* The pattern AMI is now Debian 13 (trixie) / PHP 8.4 instead of Ubuntu 22.04 / PHP 8.1; the SSH user for `asg_key_name` is now `admin` (was `ubuntu`). SFTP access for the `wordpress` user is unchanged. Check plugins and themes for PHP 8.4 support before updating a stack.
* The Aurora MySQL engine moves from 3.04.2 to 3.10.6 LTS (in-place upgrade on stack update; plan a maintenance window)
* No module variable or output changes (the template only renames its AMI parameter to `AsgAmiIdv320`, which the module leaves at its default); `template_url` updated to the new Marketplace-hosted version
* Tests: use the current test-account ACM certificate

# 3.1.0

* Update to OE WordPress Pattern version 3.1.0 - WordPress 7.0.2 (was 6.9.4). No CloudFormation parameter changes; `template_url` updated to the new Marketplace-hosted version.

# 3.0.0

* Update to OE WordPress Pattern version 3.0.0 - WordPress 6.9.4, Aurora MySQL 8.0, EFS-backed wp-content, optional NLB SFTP. See the pattern repo CHANGELOG for breaking changes (notably the AMI parameter rename to `AsgAmiIdv300`, which means existing 2.x stacks cannot be updated in place).

# 2.1.0

* Update to OE WordPress Pattern version 2.1.0 - WordPress version 6.7.2
* Adding EnableSftp parameter
* Adding SftpIngressCidr parameter

# 2.0.1

* Adding AsgKeyName variable

# 2.0.0

* Update to OE Pattern version 2.0.0 - WordPress version 6.6.1
* Add tests

# 0.1.1

* Update to WordPress product version 1.4.1 - still testing

# 0.1.0

* Initial module development
