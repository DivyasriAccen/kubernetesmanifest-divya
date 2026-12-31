node {
    stage('Clone repository') {
        checkout scm
    }

    stage('Update GIT') {
        withCredentials([usernamePassword(
            credentialsId: 'github-creds',
            usernameVariable: 'GIT_USERNAME',
            passwordVariable: 'GIT_PASSWORD'
        )]) {
            sh '''
                set -eu

                git config user.name "DivyasriAccen"
                git config user.email "divya@users.noreply.github.com"

                cat deployment.yaml

                sed -i "s|image: divyasri0200/test:.*|image: divyasri0200/test:${DOCKERTAG}|" deployment.yaml

                cat deployment.yaml

                git add deployment.yaml

                if ! git diff --cached --quiet; then
                    git commit -m "Update Docker image tag to ${DOCKERTAG}"
                fi

                git -c credential.helper='!f() { echo "username=$GIT_USERNAME"; echo "password=$GIT_PASSWORD"; }; f' \
                    push https://github.com/DivyasriAccen/kubernetesmanifest-divya.git HEAD:main
            '''
        }
    }
}
