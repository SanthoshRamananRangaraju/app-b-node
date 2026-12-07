def postPrComment(String result) {
  if (!env.CHANGE_ID) {
    echo 'Not a pull request build (CHANGE_ID is empty). Skipping PR comment.'
    return
  }

  def sha = sh(script: 'git rev-parse --short HEAD', returnStdout: true).trim()
  def repo = sh(script: 'git remote get-url origin | sed "s#^https://github.com/##; s#\\.git\\$##"', returnStdout: true).trim()
  def bodyText = "Jenkins Project 1 CI result: **${result}** | Build #${env.BUILD_NUMBER} | Commit `${sha}` | ${env.BUILD_URL}"
  writeFile file: 'pr-comment.json', text: groovy.json.JsonOutput.toJson([body: bodyText])

  withEnv(["GH_REPO=${repo}"]) {
    withCredentials([usernamePassword(credentialsId: 'github-app-b', usernameVariable: 'GH_USER', passwordVariable: 'GH_TOKEN')]) {
      sh '''
        set +x
        http_code=$(curl -sS -o pr-comment-resp.json -w "%{http_code}" \
          -X POST \
          -H "Authorization: Bearer ${GH_TOKEN}" \
          -H "Accept: application/vnd.github+json" \
          -H "X-GitHub-Api-Version: 2022-11-28" \
          --data @pr-comment.json \
          "https://api.github.com/repos/${GH_REPO}/issues/${CHANGE_ID}/comments")
        echo "GitHub comment API HTTP ${http_code}"
        if [ "${http_code}" -lt 200 ] || [ "${http_code}" -ge 300 ]; then
          cat pr-comment-resp.json
          exit 1
        fi
      '''
    }
  }
}

pipeline {
  agent any

  tools {
    nodejs 'node-22'
  }

  options {
    timestamps()
    timeout(time: 10, unit: 'MINUTES')
    disableConcurrentBuilds()
  }

  stages {
    stage('Checkout Info') {
      steps {
        sh '''
          echo "BRANCH_NAME=${BRANCH_NAME}"
          echo "CHANGE_ID=${CHANGE_ID}"
          echo "GIT_COMMIT=$(git rev-parse HEAD)"
          node -v
          npm -v
        '''
      }
    }

    stage('Install') {
      steps {
        sh 'npm ci'
      }
    }

    stage('Test') {
      steps {
        sh 'npm test'
      }
    }

    stage('Build') {
      steps {
        sh 'npm run build'
      }
    }
  }

  post {
    success {
      script { postPrComment('SUCCESS') }
    }
    failure {
      script { postPrComment('FAILURE') }
    }
  }
}
