test rc3
uu
dot set up
await test.step('Save the dashboard and verify the charts persist after reopening', async () => {
        const dashboardUrl = new URL(page.url());
        const dashboardId = dashboardUrl.pathname.split('/')[3];
        if (!dashboardId) throw new Error('Cannot identify the dashboard to save.');
        const save = page.getByRole('button', { name: 'Save dashboard', exact: true });
        const [response] = await Promise.all([
            page.waitForResponse(response => {
                const url = new URL(response.url());
                const request = response.request();
                return url.origin === dashboardUrl.origin
                    && /^(PATCH|POST|PUT)$/.test(request.method())
