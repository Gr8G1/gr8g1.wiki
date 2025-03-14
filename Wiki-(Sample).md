✔ **이렇게 작성하면 GitHub Wiki에서 가독성이 좋은 문서가 됩니다.** 🚀

---

## ✅ **GitHub Wiki 페이지 생성 방법**
### 1️⃣ **Wiki 활성화**
1. **GitHub 리포지토리 → Settings → Features → Wiki 활성화**
2. Wiki 탭이 나타나면 클릭하여 새 페이지 작성 가능

### 2️⃣ **로컬에서 GitHub Wiki 관리**
GitHub Wiki는 **리포지토리처럼 별도의 Git 저장소**로 관리할 수 있습니다.

```sh
git clone https://github.com/{username}/{repo}.wiki.git
cd {repo}.wiki
echo "# My GitHub Wiki" > Home.md
git add Home.md
git commit -m "초기 Wiki 생성"
git push