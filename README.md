
```
#!Java

private void publishToVk() {
        if (!mSimpleVk.isLogin()) {
            mSimpleVk.login(new SimpleVk.OnLoginListener() {
                @Override
                public void onLogin() {
                    Photo photo = new Photo(bytes);
                    photo.addDescription("I'm so crazy");
                    mSimpleVk.publish(photo, new SimpleVk.OnPublishListener() {
                        @Override
                        public void onComplete(String id) {
                            Log.w("API", "onComplete");
                        }

                        @Override
                        public void onThinking() {
                        }

                        @Override
                        public void onException(Throwable throwable) {
                        }

                        @Override
                        public void onFail(String reason) {
                        }
                    });
                }

                @Override
                public void onNotAcceptingPermissions() {
                }

                @Override
                public void onThinking() {
                }

                @Override
                public void onException(Throwable throwable) {
                }

                @Override
                public void onFail(String reason) {
                }
            });
        }    
}
```