# Student Portfolio

A small, responsive portfolio made with plain HTML, CSS, and JavaScript. The
GitHub Actions workflow copies the site to an Ubuntu EC2 instance whenever you
push to the `main` branch.

## Files

- `index.html` contains the page content.
- `style.css` contains the colors, layout, and responsive styles.
- `script.js` adds the "Say hello" button interaction.
- `.github/workflows/deploy.yml` deploys the site to EC2.

## View it on your computer

Open `index.html` in a web browser. There is no build step or package install.

## Prepare the EC2 instance

Connect to your Ubuntu instance over SSH, then install and start Nginx:

```bash
sudo apt update
sudo apt install nginx
sudo systemctl enable --now nginx
```

Allow HTTP (port 80) in the EC2 security group. The GitHub Actions workflow
copies the files to Nginx's default web directory, `/var/www/html`. Give your
SSH user permission to update that directory:

```bash
sudo chown -R "$USER":"$USER" /var/www/html
```

## Set up automatic deployment

Push this project to a GitHub repository and make sure its default branch is
named `main`. In the repository, open **Settings → Secrets and variables →
Actions** and add these repository secrets:

| Secret | Value |
| --- | --- |
| `EC2_HOST` | The public IP address or DNS name of your EC2 instance |
| `EC2_USER` | Your Ubuntu SSH user, usually `ubuntu` |
| `EC2_SSH_KEY` | The private SSH key used to connect to the instance |

After setup, each push to `main` starts the deployment workflow. You can check
its progress in the repository's **Actions** tab, then visit the instance's
public IP address in a browser.

Keep the private SSH key in GitHub Secrets only; do not add it to the repository.
